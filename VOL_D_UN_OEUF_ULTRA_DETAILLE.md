# Vol d’un œuf — fonctionnement complet et contrôleurs impliqués

Ce document décrit le vol d’un œuf de zone dans **Steal An Egg**, depuis sa détection dans le monde jusqu’à sa confirmation dans l’inventaire du joueur. Il couvre le comportement natif observé dans Roblox Studio et l’orchestration utilisée par `SEA_V2/Scripts/GameplayEngine.lua`.

> **Limite importante de l’analyse** — les scripts serveur qui traitent les `RemoteFunction` et `RemoteEvent` ne figurent pas dans la copie client inspectée. Le contrat réseau, les données envoyées et les réponses observables sont certains. En revanche, les contrôles internes exacts du serveur ne doivent pas être inventés. Ils sont donc signalés comme « validation serveur non visible ».

## 1. Résumé du parcours

```text
Œuf Slot/Dropped détecté
        │
        ▼
Sélection selon les règles SEA (rareté, revenu, cible manuelle…)
        │
        ▼
Sortie de la zone sûre et franchissement de SeparationLine
        │
        ▼
Approche physique de BottomCFrame à 8 studs maximum
        │
        ▼
EggState.CarryFieldEgg(uid, firstAreaSlotKey)
        │ InvokeServer
        ▼
EggWorld.AskFieldEggCarry
        │
        ├── refus : raison renvoyée, nouvel essai éventuel
        │
        └── accepté : attente de EggWorld.FieldEggCarry
                            │
                            ▼
                   CarryChanged(IsCarrying=true)
                            │
            ┌───────────────┼────────────────┐
            ▼               ▼                ▼
       œuf porté       vitesse adaptée   garde réveillée
            │               │                │
            └───────────────┴────────────────┘
                            │
                            ▼
                  course vers la zone sûre
                            │
                            ▼
             franchissement inverse de SeparationLine
                            │
                            ▼
         serveur retire le port et attribue l’œuf au joueur
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
    FieldEggRedeemVerdict            OwnerShifted
              │                           │
              ▼                           ▼
        FieldClaimed                 OwnerRefreshed
              └─────────────┬─────────────┘
                            ▼
          vérification UID dans EggState/Save/Tool
                            │
                            ▼
                    vol SEA confirmé
```

Le prompt visuel `Steal` n’est pas simulé par SEA. SEA appelle directement la même fonction native que le prompt : `EggState.CarryFieldEgg`. Cette fonction reste soumise à la validation du serveur.

## 2. Contrôleurs et modules concernés

| Module natif | Rôle dans le vol |
|---|---|
| `ReplicatedStorage.Client.EggState` | Cache client des œufs, demande de port, demande de lâcher, événements de port et de réclamation. |
| `ReplicatedStorage.Shared.Remotes.EggWorld` | Répertoire typé des fonctions et événements réseau des œufs. |
| `ReplicatedStorage.Shared.Types.AreaEggs` | États, raisons de lâcher et structures de données autorisées. |
| `ReplicatedStorage.Controllers.Game.AreaEggsController` | Affichage des œufs de zone, prompt `Steal`, conditions locales d’activation. |
| `AreaEggsController.CarryRunBackEffects` | Interface masquée, outils retirés, musique et effets de course après la prise. |
| `AreaEggsController.RareEggHighlight` | Présentation visuelle des œufs rares ; n’accorde aucun droit de port. |
| `ReplicatedStorage.Shared.Util.AreaEggSlotIdentity` | Calcule l’identité stable du nid et la clé `AreaId:NestId` de la première zone. |
| `ReplicatedStorage.Shared.Util.GuardAreaGeometry` | Détermine de quel côté de `SeparationLine` se trouve le joueur. |
| `ReplicatedStorage.Client.ToolGameplayGuard` | Vérifie l’entrée dans l’arène et interdit certains outils dans la zone sûre. |
| `ReplicatedStorage.Controllers.Game.GuardAreasController` | Installe les gardes locaux et synchronise leur activation. |
| `GuardAreasController.ForestGuardRuntime` | Relie l’œuf volé à la garde de la forêt et envoie les frappes/récupérations de garde. |
| `ReplicatedStorage.Shared.Modules.GuardAreas.GuardComponent` | Machine d’états visuelle de la garde : sommeil, réveil, poursuite, récupération, retour. |
| `ReplicatedStorage.Shared.Util.WalkSpeedGovernor` | Calcule et applique la vitesse finale du joueur à `Humanoid.WalkSpeed`. |
| `ReplicatedStorage.Client.SpeedPowerProjection` | Projette la puissance de vitesse sauvegardée/affichée ; elle alimente la vitesse normale, pas l’autorité de vol. |
| `SEA_V2/Scripts/GameplayEngine.lua` | Sélection, déplacement, demande de port, récupération après chute et confirmation robuste. |

## 3. Contrat de données d’un œuf de zone

Le type `AreaEggRecord` contient notamment :

| Champ | Signification |
|---|---|
| `Uid` | Identifiant unique et stable de cette instance d’œuf. |
| `AreaId` | Zone d’origine, par exemple `Forest`. |
| `NestId` | Identifiant du nid calculé dans la zone. |
| `AssetCategory` | Animal/œuf rendu et utilisé pour les informations de rareté/revenu. |
| `AssetScale`, `AssetEyeColor`, `AssetColorSeed`, `AssetColorIndex` | Paramètres visuels. |
| `Mutations`, `BaseMutation`, `HasParasite` | Mutations natives du contenu. |
| `BottomCFrame` | Position de référence au sol, utilisée par SEA pour l’approche. |
| `BoundsCFrame`, `BoundsSize` | Volume de l’œuf. |
| `State` | État courant : `Slot`, `Carried`, `Dropped`, `GuardCarried` ou `Claimed`. |
| `CarrierUserId` | Utilisateur qui le porte lorsque l’état le permet. |
| `DroppedAt` | Instant de chute éventuel. |
| `Version` | Version du record, utile pour rejeter les mises à jour anciennes. |

### États utiles

```text
Slot         : œuf encore dans son nid.
Carried      : œuf porté par un joueur.
Dropped      : œuf au sol, encore récupérable.
GuardCarried : œuf repris et transporté par une garde.
Claimed      : œuf attribué ; il n’est plus une cible de terrain.
```

### Raisons natives de lâcher

`PlayerRequest`, `GuardHit`, `PlayerSlap`, `Rewind`, `CharacterRemoving`, `HumanoidDied`, `PlayerRemoving`, `External` et `OutOfBounds`.

Ces raisons ne confirment jamais un vol réussi. Elles expliquent uniquement pourquoi le port a été interrompu.

## 4. Détection et sélection par SEA

SEA lit les records avec `EggState.ReadFieldEggs()`/`ReadFieldEgg(uid)`. Seuls les records encore exploitables sont retenus. Une cible conserve son `Uid` : son modèle, sa position et même son état peuvent changer pendant le trajet, mais l’identité recherchée ne change pas.

Une fois la cible choisie, SEA crée un contexte de cycle contenant notamment :

```lua
local contexte = {
    uid = record.Uid,
    categorie = record.AssetCategory,
    phase = "SELECTED",
    portVu = false,
    demandeAcceptee = false,
    perteDuPortA = nil,
    surveillerReapparition = false,
}
```

Les phases principales sont :

1. `SELECTED` — cible validée.
2. `APPROACH` — déplacement physique vers `BottomCFrame`.
3. `CARRY_PENDING` — demande envoyée, attente de l’état autoritaire.
4. `RETURN` — retour vers la zone sûre avec l’œuf.
5. `CONFIRM_CLAIM` — contrôle de la présence réelle dans l’inventaire.
6. `FOLLOW` — autre joueur porte momentanément l’œuf ciblé ; SEA suit la situation au lieu de confondre cet œuf avec un autre.

## 5. Entrée dans la zone de gameplay

### 5.1 `SeparationLine`

`GuardAreaGeometry` calcule une profondeur signée :

```lua
local profondeur = separationLine.CFrame.LookVector:Dot(
    positionMonde - separationLine.Position
)

local estDansLaZoneDeVol = profondeur > 0
local estDansLaZoneSure = not estDansLaZoneDeVol
```

Le franchissement vers l’intérieur est un passage de `<= 0` à `> 0`. Le retour sûr est le franchissement inverse.

### 5.2 `ToolGameplayGuard`

L’entrée locale est considérée valide lorsque :

- le personnage se trouve du côté gameplay de `SeparationLine`, ou dans une arène spéciale reconnue ;
- il ne se trouve pas dans un objet marqué avec le tag de zone sûre ;
- le personnage et son `HumanoidRootPart` existent.

SEA vérifie ces conditions avant chaque demande de port. Arriver visuellement près de l’œuf ne suffit donc pas.

### 5.3 Pause Red Light / Green Light

Pendant tout déplacement en zone de vol, SEA observe les attributs du `Workspace` :

```lua
if workspace:GetAttribute("RLGL_Giant") ~= nil
and workspace:GetAttribute("RLGL_Light") == "Red" then
    -- Arrêter temporairement le déplacement sans abandonner la cible.
end
```

Cette règle s’applique même si l’œuf actuellement visible n’intéresse pas SEA : c’est le déplacement du joueur qui est contrôlé.

## 6. Approche physique de l’œuf

Le prompt natif possède les propriétés suivantes :

```text
Name                  = CarryAreaEgg
ActionText            = Steal
ObjectText            = Egg
MaxActivationDistance = 8
HoldDuration          = 1.2 s, ou 0.25 s si FastEggPickupTime est actif
RequiresLineOfSight   = false
Style                 = Custom
```

SEA respecte la limite importante de **8 studs** avant l’appel natif. Il utilise `Humanoid:MoveTo`, rafraîchit la position de la cible et freine l’inertie à l’approche. Une fin de `MoveTo` avec `reached == false` n’est jamais traitée comme une arrivée.

Paramètres actuels de l’orchestration :

```text
rafraîchissement du déplacement  : 0,10 s
rafraîchissement cible lointaine : 4 s
distance de demande              : 8 studs
rayon d’arrivée précise          : 3 studs
analyse générale                 : 0,25 s
```

## 7. Le prompt natif et l’appel direct utilisé par SEA

Le callback natif du prompt réalise essentiellement ceci :

```lua
local function quandLeJoueurDeclencheLePrompt(recordOeuf)
    -- Les consommables de mutation équipés bloquent cette interaction.
    if outilEquipeEstUnConsommableDeMutation() then
        return
    end

    local cleNidPremiereZone = nil
    if IdentiteNid.RessembleAUnUidDePremiereZone(recordOeuf.Uid) then
        cleNidPremiereZone = IdentiteNid.FormerCle(
            recordOeuf.AreaId,
            recordOeuf.NestId
        )
    end

    EtatOeufs.DemanderDePorter(recordOeuf.Uid, cleNidPremiereZone)
end
```

SEA appelle directement `EggState.CarryFieldEgg(uid, slotKey)` après avoir reproduit les contrôles de zone et de distance. Il n’utilise ni clic écran ni `fireproximityprompt` pour ce vol.

### Clé de nid de première zone

Pour un UID commençant par `FirstAreaEgg_`, le serveur attend aussi une clé stable :

```lua
local firstAreaSlotKey = areaId .. ":" .. nestId
-- Exemple de forme : Forest:Slot_003
```

Les nids sont classés selon la position de leur `EggSpotBottom` (X, puis Z, puis Y, puis nom), puis nommés `Slot_001`, `Slot_002`, etc. Ne pas recalculer ce classement d’une autre manière : une mauvaise clé peut faire refuser la demande.

## 8. Appel réseau exact de la prise

`EggState.CarryFieldEgg` appelle une **RemoteFunction**, pas un `RemoteEvent` :

```lua
local reponse = EggWorld.AskFieldEggCarry:InvokeServer({
    Uid = uidCible,
    FirstAreaSlotKey = firstAreaSlotKey, -- nil hors première zone
})
```

Le retour est normalisé en un résultat du type « accepté/refusé + raison ». SEA enveloppe l’appel dans `pcall`, effectue jusqu’à cinq tentatives et attend environ `0,15 s` entre les tentatives rapides.

Contrôles refaits juste avant l’appel :

- le joueur est réellement dans la zone gameplay ;
- le record existe encore ;
- son état est `Slot` ou `Dropped` ;
- la distance 3D jusqu’à la position vivante est au plus 8 studs ;
- la clé de première zone est présente si elle est requise.

> Il n’existe donc **aucun `FireServer` de SEA pour « déclarer l’œuf volé »**. La demande de prise passe par `AskFieldEggCarry:InvokeServer`. Le serveur décide ensuite si le port est valide.

## 9. Comment le port est déclaré au client

Après validation serveur, le client reçoit :

```text
EggWorld.FieldEggCarry.OnClientEvent(carryState)
```

`EggState` valide la structure, remplace son cache de port et déclenche :

```lua
EggState.CarryChanged:Fire(copieDuNouvelEtat)
```

Le `carryState` contient :

| Champ | Rôle |
|---|---|
| `IsCarrying` | `true` lorsque le joueur porte effectivement un œuf. |
| `Uid` | UID de l’œuf porté. |
| `AreaId` | Zone d’origine. |
| `AssetCategory` | Catégorie de l’œuf. |
| `RunBackWakeDelayRequired` | Attend éventuellement l’état `Chasing` de la garde avant les effets. |
| `GuardDisabled` | Indique que la présentation de garde peut être neutralisée. |
| `SpeedMultiplier` | Multiplicateur de vitesse de port fourni par l’état autoritaire. |

SEA ne considère pas le simple retour de `InvokeServer` comme une preuve finale. Il attend que `CarryChanged.IsCarrying == true` **et que l’UID reçu soit l’UID demandé**.

## 10. Contrôleur de vitesse du joueur

### 10.1 Source de la vitesse normale

`SpeedPowerProjection` lit la puissance de vitesse sauvegardée et les éventuels attributs de remplacement. Cette valeur est projetée vers une vitesse de progression. Elle représente la vitesse normale du joueur avant contraintes temporaires.

`WalkSpeedGovernor` est le point central qui écrit réellement dans :

```lua
humanoid.WalkSpeed = vitesseFinale
```

Sa vitesse de base par défaut est `Constants.BASE_WALK_SPEED`, actuellement `16`, mais elle peut être recalée par `Rebase` selon la progression.

### 10.2 Ordre de calcul

Le gouverneur applique les règles suivantes :

```lua
local function calculerVitesseFinale(etat)
    local sommeBonus = 0
    local malus = {}

    for _, modificateur in ipairs(etat.modificateurs) do
        if modificateur.type == "positive" then
            sommeBonus += modificateur.valeur
        elseif modificateur.type == "malus" then
            table.insert(malus, modificateur.valeur)
        end
    end

    -- Les bonus positifs sont additionnés ensemble.
    local vitesseCalculee = etat.vitesseDeBase * (1 + sommeBonus)

    -- Les malus sont ensuite multipliés un par un.
    for _, valeur in ipairs(malus) do
        vitesseCalculee *= (1 + valeur)
    end

    vitesseCalculee = math.max(0, vitesseCalculee)

    -- S’il existe plusieurs remplacements, le plus restrictif gagne.
    local vitesseFinale = vitesseCalculee
    for _, remplacement in pairs(etat.remplacements) do
        vitesseFinale = math.min(vitesseFinale, remplacement.valeur)
    end

    -- Toutes les limites maximales sont ensuite appliquées.
    for _, plafond in pairs(etat.plafonds) do
        vitesseFinale = math.min(vitesseFinale, plafond)
    end

    return vitesseFinale
end
```

API native importante :

```text
new(baseSpeed?)                  crée le gouverneur
Bind(humanoid?)                  lie/délie le Humanoid
Rebase(newBaseSpeed)             remplace la vitesse de base
Attach(id, type, value, source)  ajoute un bonus ou malus nommé
Detach(id)                       retire ce modificateur
Override(id, speed?, source)     impose une vitesse temporaire
Cap(id, speed?)                  ajoute/retire un plafond
DetachSource(source)             retire toutes les règles d’une source
CurrentSpeed()                   retourne la vitesse effectivement appliquée
Destroy()                        délie le Humanoid
```

### 10.3 Vitesse pendant le port

Le champ `carryState.SpeedMultiplier` fait partie de l’état de port envoyé par le serveur. Le code consommateur doit le traiter comme une contrainte temporaire liée à la source « port d’œuf », puis retirer cette contrainte lorsque `IsCarrying` redevient faux.

Réécriture pédagogique :

```lua
local function synchroniserVitesseAvecOeuf(etatPort, gouverneur)
    local IDENTIFIANT = "PortOeufDeZone"
    local SOURCE = "AreaEggCarry"

    -- Toujours nettoyer l’ancienne règle avant de traiter le nouvel état.
    gouverneur:DetachSource(SOURCE)

    if not etatPort.IsCarrying then
        -- La vitesse normale est automatiquement recalculée.
        return
    end

    local multiplicateur = etatPort.SpeedMultiplier
    if type(multiplicateur) ~= "number" then
        return
    end

    -- Représentation claire de l’intention : modifier la vitesse pendant le port.
    -- L’intégration exacte peut utiliser Attach, Override ou Cap selon la règle serveur.
    gouverneur:Attach(
        IDENTIFIANT,
        "malus",
        multiplicateur - 1,
        SOURCE
    )
end
```

Cette réécriture explique le contrat ; elle ne prétend pas remplacer un branchement serveur absent de la copie client. SEA, de son côté, utilise le déplacement physique du `Humanoid` et ne modifie pas directement `Humanoid.WalkSpeed` pour contourner la règle de port.

## 11. Effets de course de retour

`CarryRunBackEffects` écoute `EggState.CarryChanged`.

À la prise :

1. il trouve le `Humanoid` local ;
2. il appelle `Humanoid:UnequipTools()` ;
3. il masque une partie de l’interface via `HiddenUIHandler.Acquire()` ;
4. il attend éventuellement que la garde passe à `GuardState == "Chasing"` ;
5. il active la musique, les effets d’écran et l’état musical « carrying area egg ».

À la fin du port ou à `CharacterRemoving` :

1. il invalide les attentes en cours avec un compteur de génération ;
2. il déconnecte le signal de la garde ;
3. il arrête effets et musique ;
4. il libère le masquage d’interface ;
5. les contraintes temporaires, dont la vitesse de port, doivent disparaître avec l’état de port.

## 12. Contrôleur des gardes

### 12.1 Installation

`GuardAreasController` parcourt `Workspace.World.Areas.GuardAreas`. Pour chaque modèle de zone, il installe un `GuardComponent`. La forêt reçoit en plus un `ForestGuardRuntime` spécialisé.

Au démarrage, le contrôleur demande l’état d’activation :

```lua
local etat = GuardPatrol.AskEnabled:InvokeServer()
```

Il écoute ensuite :

```text
GuardPatrol.Rouse.OnClientEvent
GuardPatrol.EnabledShifted.OnClientEvent
```

### 12.2 Machine d’états de la garde

Le modèle de garde expose notamment les attributs :

```text
TargetPlayer
Sleeping
GuardState
AreaId
WakeTargetPlayer
```

États lisibles :

```text
Sleeping → Waking → Chasing → RetrievingEgg → ReturningHome
```

Le `GuardComponent` ajuste sa propre `Humanoid.WalkSpeed`, ses animations, sa cible et son retour. Ces écritures concernent **le Humanoid de la garde**, pas celui du joueur.

### 12.3 Comment la garde associe l’œuf au joueur

`ForestGuardRuntime` enregistre l’UID comme volé lorsque l’un des signaux suivants le prouve :

- le record Forest est `Carried` avec `CarrierUserId == LocalPlayer.UserId` ;
- `EggState.CarryChanged` annonce le même UID, la catégorie et `AreaId == "Forest"` ;
- pour les UID `FirstAreaEgg_…`, l’identité encodée correspond au joueur local selon le contrat natif.

Réécriture pédagogique :

```lua
local function mettreAJourLaCibleDeLaGarde(record)
    if record.AreaId ~= "Forest" then
        return
    end

    local estPorteParMoi = record.State == "Carried"
        and record.CarrierUserId == Players.LocalPlayer.UserId

    if estPorteParMoi then
        local rangRarete = calculerRangRarete(record.AssetCategory)
        garde:RegisterStolenEgg(
            Players.LocalPlayer,
            record.Uid,
            rangRarete
        )
    elseif record.State == "Dropped" then
        garde:RegisterDroppedEgg(record.Uid, record.BottomCFrame.Position)
    end
end
```

### 12.4 `FireServer` réellement liés à la garde

Lorsqu’une attaque locale de la garde touche le porteur :

```lua
GuardPatrol.ForestStrike:FireServer({
    EggUid = uidDeLOeuf,
    GuardCFrame = racineDeLaGarde.CFrame,
})
```

Lors de la reprise puis du dépôt de l’œuf par la garde :

```lua
GuardPatrol.ForestHandoff:FireServer({
    Kind = "Attached",
    EggUid = uidDeLOeuf,
})

GuardPatrol.ForestHandoff:FireServer({
    Kind = "Deposited",
    EggUid = uidDeLOeuf,
})
```

Ces événements décrivent l’interaction de la garde. Ils ne doivent jamais être envoyés par SEA pour prétendre qu’un vol a réussi.

Le résultat autoritaire d’un coup de garde revient par les changements `EggWorld` : l’œuf peut devenir `Dropped`, `GuardCarried` ou réapparaître dans son nid. Le détail de la validation serveur de `ForestStrike` n’est pas visible côté client.

## 13. Course de retour et récupération après incident

Une fois le port confirmé, SEA se dirige vers le centre de `Workspace.World.Areas.StartArea`. Le déplacement de la zone de vol reste un `Humanoid:MoveTo` physique.

Pendant ce retour, SEA surveille simultanément :

- `CarryChanged` — port conservé ou perdu ;
- `FieldShifted` — nouvel état/position du même UID ;
- `FieldGone` — retrait du terrain ;
- `FieldClaimed` — verdict de réclamation ;
- `OwnerRefreshed` — inventaire propriétaire mis à jour.

Si le port disparaît avant la zone sûre :

1. SEA mémorise l’instant de perte ;
2. il cherche **le même UID**, pas simplement un œuf de même catégorie ;
3. s’il est `Dropped`, il revient le récupérer ;
4. s’il est porté par un autre joueur, il peut suivre ce porteur ;
5. si l’œuf réapparaît au nid, il relance l’approche ;
6. si aucune progression n’est observée avant le délai, la cible passe temporairement en cooldown.

Délais actuels importants :

```text
requête/attente de prise : 10 s
confirmation du claim   : 12 s
absence de mouvement    : 10 s
cooldown cible échouée  : 10 s
```

## 14. Comment l’œuf devient réellement « volé »

Le client ne possède aucune fonction locale qui décrète définitivement « cet œuf appartient maintenant au joueur ». La séquence observable est :

1. le joueur porte l’UID autorisé ;
2. il franchit `SeparationLine` vers la zone sûre ;
3. le serveur retire le port ;
4. le serveur envoie `FieldEggRedeemVerdict` et/ou met à jour les œufs du propriétaire avec `OwnerShifted` ;
5. `EggState` déclenche `FieldClaimed` et `OwnerRefreshed` ;
6. SEA vérifie l’inventaire réel.

`FieldEggRedeemVerdict` contient les informations de présentation (`AssetCategory`, nom, rareté, couleur, position), mais pas nécessairement l’UID. C’est pourquoi SEA ne se contente pas du toast « You stole an EGG! ».

### Preuve principale utilisée par SEA

Le succès est confirmé si l’UID exact apparaît dans au moins une source autoritaire locale :

```lua
EggState.ReadOwnedEgg(localUserId, uid)
Save.Peek().EggInventory[uid]
un Tool d’œuf possédant ce même UID
```

### Repli secondaire

Si le verdict ne transporte pas l’UID, SEA peut accepter la combinaison suivante :

- `FieldClaimed` a bien été observé ;
- un nouvel UID est apparu dans l’inventaire depuis le début du cycle ;
- sa `AssetCategory` correspond à la cible.

Ce repli n’est utilisé qu’après la preuve événementielle, afin d’éviter de confondre un ancien œuf de même catégorie avec le vol courant.

## 15. Inventaire complet des appels réseau du parcours

### Fonctions appelées par le client

| RemoteFunction | Charge utile | Usage |
|---|---|---|
| `EggWorld.AskFieldEggSnapshot` | aucune | Synchroniser l’ensemble des œufs de terrain. |
| `EggWorld.AskFieldEggCarry` | `{Uid, FirstAreaSlotKey?}` | Demander de porter l’œuf. Appel central du vol. |
| `EggWorld.AskFieldEggDrop` | `{Reason}` | Demander volontairement de lâcher l’œuf. SEA ne l’utilise pas pour réussir le vol. |
| `GuardPatrol.AskEnabled` | aucune | Lire l’état actif des gardes. |

### Événements reçus par le client

| RemoteEvent | Effet local |
|---|---|
| `EggWorld.FieldEggShifted` | Met à jour un record et déclenche `FieldShifted`. |
| `EggWorld.FieldEggGone` | Retire un UID et déclenche `FieldGone`. |
| `EggWorld.FieldEggBatchShifted` | Remplace/met à jour un lot et déclenche `FieldRefreshed`. |
| `EggWorld.FieldEggCarry` | Met à jour l’état de port et déclenche `CarryChanged`. |
| `EggWorld.FieldEggRedeemVerdict` | Déclenche `FieldClaimed` et la présentation de réussite. |
| `EggWorld.OwnerShifted` | Met à jour l’inventaire propriétaire et déclenche `OwnerRefreshed`. |
| `GuardPatrol.Rouse` | Lance la présentation de réveil de garde. |
| `GuardPatrol.EnabledShifted` | Synchronise l’activation/version de garde. |

### Événements envoyés par le runtime natif de garde

| RemoteEvent | Charge utile |
|---|---|
| `GuardPatrol.ForestStrike` | `{EggUid, GuardCFrame}` |
| `GuardPatrol.ForestHandoff` | `{Kind="Attached"|"Deposited", EggUid}` |

### Autres remotes présents mais hors prise directe

Le dossier `EggWorld` contient aussi `AskDoffTool`, `AskEggRecord`, `AskFieldEggRarityShows`, `AskFinishHatch`, `AskHatch`, `AskLiveSnapshot`, `AskPlaceEgg`, `AskSkipGrowth`, `AskWearTool`, ainsi que les événements de rareté, cycle et propriétaire. Ils ne sont pas nécessaires pour prendre puis réclamer un œuf de zone.

## 16. Propriétés modifiées pendant le parcours

| Objet | Propriété/attribut | Auteur | Pourquoi |
|---|---|---|---|
| `Humanoid` joueur | `WalkSpeed` | `WalkSpeedGovernor` | Appliquer vitesse de base, bonus, malus, override et cap. |
| `Humanoid` joueur | cible de `MoveTo` | SEA | Approche et retour physiques. |
| `Humanoid` joueur | outils équipés | `CarryRunBackEffects` | `UnequipTools()` à la prise. |
| UI locale | visibilité | `HiddenUIHandler` | Présentation de course avec l’œuf. |
| garde | `GuardState` | `GuardComponent` | Sommeil/réveil/poursuite/récupération/retour. |
| garde | `Sleeping`, `TargetPlayer`, `WakeTargetPlayer`, `AreaId` | `GuardComponent` | Synchronisation de la poursuite. |
| `Humanoid` garde | `WalkSpeed` | `GuardComponent` | Vitesse propre de la garde. |
| racine garde | `Anchored`, vitesse physique | `GuardComponent` | Transitions et récupération. |
| clone visuel garde | `LocalTransparencyModifier`, `CanCollide`, `CanQuery`, `CanTouch` | `ForestGuardRuntime` | Remplacer/masquer la présentation locale authored sans changer l’autorité serveur. |
| effets de garde | `Enabled` des ParticleEmitter/Beam/Trail/BillboardGui | `ForestGuardRuntime` | Présentation locale. |
| `Workspace` | lecture de `RLGL_Giant`, `RLGL_Light` | SEA | Pause de mouvement au feu rouge ; aucune écriture. |

SEA ne modifie pas le record de l’œuf pour le faire passer artificiellement à `Carried` ou `Claimed`. Ces états viennent du serveur.

## 17. Réécriture pédagogique des contrôleurs

Les extraits suivants ne sont pas des copies du bytecode décompilé. Ils reformulent le comportement avec des noms français afin de rendre les responsabilités compréhensibles.

### 17.1 `EtatOeufsClient` — équivalent lisible de `EggState`

```lua
local EtatOeufsClient = {}

EtatOeufsClient.PortModifie = Signal.new()
EtatOeufsClient.OeufTerrainModifie = Signal.new()
EtatOeufsClient.OeufTerrainRetire = Signal.new()
EtatOeufsClient.OeufReclame = Signal.new()
EtatOeufsClient.InventaireProprietaireModifie = Signal.new()

local oeufsDuTerrainParUid = {}
local oeufsPossedesParUtilisateur = {}
local etatPortActuel = { IsCarrying = false }

function EtatOeufsClient.DemanderDePorter(uid, cleNidPremiereZone)
    assert(type(uid) == "string", "UID obligatoire")

    -- RemoteFunction : le serveur répond immédiatement accepté/refusé.
    return Remotes.EggWorld.AskFieldEggCarry:InvokeServer({
        Uid = uid,
        FirstAreaSlotKey = cleNidPremiereZone,
    })
end

function EtatOeufsClient.DemanderDeLacher(raison)
    return Remotes.EggWorld.AskFieldEggDrop:InvokeServer({
        Reason = raison,
    })
end

function EtatOeufsClient.LireOeufTerrain(uid)
    return copierProfondement(oeufsDuTerrainParUid[uid])
end

function EtatOeufsClient.LireEtatPort()
    return copierProfondement(etatPortActuel)
end

Remotes.EggWorld.FieldEggCarry.OnClientEvent:Connect(function(nouvelEtat)
    verifierTypeEtatPort(nouvelEtat)
    etatPortActuel = copierProfondement(nouvelEtat)
    EtatOeufsClient.PortModifie:Fire(copierProfondement(nouvelEtat))
end)

Remotes.EggWorld.FieldEggShifted.OnClientEvent:Connect(function(record)
    verifierTypeRecord(record)
    oeufsDuTerrainParUid[record.Uid] = copierProfondement(record)
    EtatOeufsClient.OeufTerrainModifie:Fire(copierProfondement(record))
end)

Remotes.EggWorld.FieldEggGone.OnClientEvent:Connect(function(uid)
    oeufsDuTerrainParUid[uid] = nil
    EtatOeufsClient.OeufTerrainRetire:Fire(uid)
end)

Remotes.EggWorld.FieldEggRedeemVerdict.OnClientEvent:Connect(function(verdict)
    verifierTypeVerdict(verdict)
    EtatOeufsClient.OeufReclame:Fire(copierProfondement(verdict))
end)

return EtatOeufsClient
```

### 17.2 `OrchestrateurVolSEA` — logique complète simplifiée

```lua
local function volerUnOeuf(recordInitial)
    local uid = recordInitial.Uid
    local categorie = recordInitial.AssetCategory

    -- 1. Quitter proprement la zone sûre.
    sortirDuTapisSiNecessaire()
    marcherJusquaLaLigneDeSeparation()
    franchirLaLigneVersLaZoneDeVol()

    -- 2. Réapprocher la position vivante de l’UID.
    while true do
        attendreSiFeuRouge()

        local record = EggState.ReadFieldEgg(uid)
        if not record then
            return false, "L’œuf n’existe plus sur le terrain"
        end

        if record.State ~= "Slot" and record.State ~= "Dropped" then
            break
        end

        local distance = distance3D(racineJoueur.Position, record.BottomCFrame.Position)
        if distance <= 8 and joueurDansZoneGameplay() then
            break
        end

        deplacerPhysiquementVers(record.BottomCFrame.Position)
    end

    -- 3. Appeler exactement la fonction native du prompt.
    local cleNid = calculerCleNidSiPremiereZone(uid)
    local accepte, raison = EggState.CarryFieldEgg(uid, cleNid)
    if not accepte then
        return false, raison
    end

    -- 4. Ne pas confondre réponse réseau et port effectivement répliqué.
    local portConfirme = attendreEvenement(function()
        local port = EggState.ReadCarryState()
        return port.IsCarrying and port.Uid == uid
    end, 10)

    if not portConfirme then
        return false, "Port non confirmé par FieldEggCarry"
    end

    -- 5. Retour physique ; surveiller chute, garde ou autre porteur.
    while not positionDansZoneSure(racineJoueur.Position) do
        attendreSiFeuRouge()
        local port = EggState.ReadCarryState()

        if port.IsCarrying and port.Uid == uid then
            deplacerPhysiquementVers(centreStartArea())
        else
            local etat = retrouverMemeUid(uid)
            if etat == "Dropped" or etat == "Slot" then
                return volerUnOeuf(EggState.ReadFieldEgg(uid))
            elseif etat == "CarriedByOther" then
                suivreAutrePorteur(uid)
            else
                attendreReapparitionOuClaim(uid)
            end
        end
    end

    -- 6. Le vol n’est réussi que si l’inventaire le prouve.
    return attendreJusqua(12, function()
        return uidExisteDansInventaire(uid, categorie)
    end)
end
```

### 17.3 `ControleurVitesseLisible` — gouverneur réécrit

```lua
local ControleurVitesse = {}
ControleurVitesse.__index = ControleurVitesse

function ControleurVitesse.new(vitesseDeBase)
    return setmetatable({
        vitesseDeBase = vitesseDeBase or 16,
        vitesseAppliquee = vitesseDeBase or 16,
        humanoid = nil,
        modificateurs = {},
        remplacements = {},
        plafonds = {},
    }, ControleurVitesse)
end

function ControleurVitesse:LierHumanoid(humanoid)
    self.humanoid = humanoid
    if humanoid then
        humanoid.WalkSpeed = self.vitesseAppliquee
    end
end

function ControleurVitesse:Recalculer()
    local bonusAdditionnes = 0
    local malusAMultiplier = {}

    for _, regle in ipairs(self.modificateurs) do
        if regle.type == "positive" then
            bonusAdditionnes += regle.valeur
        else
            table.insert(malusAMultiplier, regle.valeur)
        end
    end

    local nouvelleVitesse = self.vitesseDeBase * (1 + bonusAdditionnes)
    for _, malus in ipairs(malusAMultiplier) do
        nouvelleVitesse *= (1 + malus)
    end
    nouvelleVitesse = math.max(0, nouvelleVitesse)

    for _, regle in pairs(self.remplacements) do
        nouvelleVitesse = math.min(nouvelleVitesse, regle.valeur)
    end
    for _, plafond in pairs(self.plafonds) do
        nouvelleVitesse = math.min(nouvelleVitesse, plafond)
    end

    if math.abs(nouvelleVitesse - self.vitesseAppliquee) >= 0.001 then
        self.vitesseAppliquee = nouvelleVitesse
        if self.humanoid then
            self.humanoid.WalkSpeed = nouvelleVitesse
        end
    end
end

return ControleurVitesse
```

### 17.4 `RuntimeGardeForetLisible`

```lua
local function connecterGardeAuxOeufs(garde)
    EggState.FieldShifted:Connect(function(record)
        if record.AreaId ~= "Forest" then
            return
        end

        if record.State == "Carried"
        and record.CarrierUserId == Players.LocalPlayer.UserId then
            garde:RegisterStolenEgg(
                Players.LocalPlayer,
                record.Uid,
                rangRarete(record.AssetCategory)
            )
        elseif record.State == "Dropped" then
            garde:RegisterDroppedEgg(record.Uid, record.BottomCFrame.Position)
        end
    end)

    garde.JoueurFrappe:Connect(function(joueur, uid, racineGarde)
        if joueur ~= Players.LocalPlayer or not uid then
            return
        end

        Remotes.GuardPatrol.ForestStrike:FireServer({
            EggUid = uid,
            GuardCFrame = racineGarde.CFrame,
        })
    end)
end
```

## 18. Conditions d’échec à diagnostiquer

| Symptôme | Vérification prioritaire |
|---|---|
| Le joueur arrive mais la demande est refusée | Distance réellement > 8, mauvais côté de `SeparationLine`, état plus `Slot/Dropped`, clé de nid incorrecte. |
| `InvokeServer` répond mais aucun œuf n’est porté | Attendre `FieldEggCarry` ; vérifier que `CarryChanged.Uid` correspond exactement. |
| Le joueur perd l’œuf en route | Lire la raison implicite : garde, slap, mort, rewind, hors limites ; rechercher le même UID. |
| Le toast apparaît mais SEA ne confirme pas | Vérifier `OwnerShifted`, `ReadOwnedEgg`, `Save.EggInventory` et Tool UID. Le toast seul n’est pas une preuve. |
| Le joueur court à une vitesse inattendue | Inspecter `WalkSpeedGovernor`: base, modifiers, overrides, caps et source liée au port. |
| La garde ne poursuit pas | Vérifier `AreaId`, `CarrierUserId`, UID, `GuardState`, activation `GuardPatrol` et côté de la ligne. |
| Le mouvement s’arrête sans raison | Vérifier `RLGL_Light == "Red"`, verrou global SEA, disparition du Humanoid ou annulation de tâche prioritaire. |

## 19. Invariants à conserver dans toute réécriture

1. Toujours suivre l’UID, jamais seulement le nom ou la catégorie.
2. Ne demander le port qu’à 8 studs maximum et dans la zone gameplay.
3. Utiliser `AskFieldEggCarry:InvokeServer`, pas un faux événement de succès.
4. Attendre `CarryChanged` avec le bon UID avant le retour.
5. Ne jamais écrire localement `State = "Claimed"`.
6. Confirmer par l’inventaire propriétaire après le franchissement sûr.
7. Nettoyer les effets et les règles de vitesse lorsque le port s’arrête.
8. Continuer à respecter les gardes, chutes, changements d’état et le feu rouge.
9. Garder les `FireServer` de garde dans leur rôle natif ; ils ne servent pas à accorder l’œuf.
10. Considérer les détails internes de validation serveur comme inconnus tant que les scripts serveur ne sont pas disponibles.

## 20. Conclusion

Un vol réussi n’est pas « un clic sur un prompt ». C’est une transaction autoritaire en plusieurs étapes : position valide, demande de port, réplication du bon UID, course sous contraintes de vitesse et de garde, franchissement vers la zone sûre, verdict serveur, puis apparition réelle dans l’inventaire. SEA reproduit l’entrée native du prompt tout en ajoutant une machine d’états robuste pour les déplacements, les pertes de port et la confirmation finale.
