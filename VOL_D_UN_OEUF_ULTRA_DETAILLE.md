# Vol d’un œuf — fonctionnement complet et contrôleurs impliqués

Ce document décrit exclusivement le fonctionnement natif du vol d’un œuf de zone dans **Steal An Egg**, depuis sa réplication dans le monde jusqu’à son attribution dans l’inventaire du joueur.

> **Limite importante de l’analyse** — les scripts serveur qui traitent les `RemoteFunction` et `RemoteEvent` ne figurent pas dans la copie client inspectée. Le contrat réseau, les données envoyées et les réponses observables sont certains. En revanche, les contrôles internes exacts du serveur ne doivent pas être inventés. Ils sont donc signalés comme « validation serveur non visible ».

## 1. Résumé du parcours

```text
Œuf Slot/Dropped détecté
        │
        ▼
Interaction du joueur avec le prompt natif `Steal`
        │
        ▼
Sortie de la zone sûre et franchissement de SeparationLine
        │
        ▼
Validation locale du prompt à 8 studs maximum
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
                    œuf attribué au joueur
```

Le prompt visuel `Steal` appelle `EggState.CarryFieldEgg`. Cette fonction transmet la demande au serveur, qui conserve l’autorité sur le port et l’attribution de l’œuf.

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
| `BottomCFrame` | Position de référence au sol utilisée pour le rendu, le prompt et les contrôles spatiaux. |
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

## 4. Réplication et affichage natifs des œufs

`EggState` maintient un cache indexé par `Uid`. `AreaEggsController` lit ce cache, crée les rendus locaux sous `Workspace.AreaEggSlotsClient` et actualise chaque œuf à la réception des événements réseau.

Le contrôleur affiche un œuf lorsque son record est dans un état visible, principalement `Slot` ou `Dropped`. Il retire ou remplace ce rendu lors de `FieldEggGone`, `FieldEggShifted`, `FieldEggBatchShifted` et `CarryChanged`.

L’`Uid` est l’identité stable du record. Le modèle visible peut être recréé, déplacé ou retiré sans que l’identité réseau de l’œuf change.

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

`AreaEggsController` utilise ces conditions pour activer ou désactiver le prompt. Arriver visuellement près de l’œuf ne suffit donc pas.

### 5.3 Pause Red Light / Green Light

L’événement natif Red Light / Green Light expose notamment les attributs suivants sur `Workspace` :

```lua
if workspace:GetAttribute("RLGL_Giant") ~= nil
and workspace:GetAttribute("RLGL_Light") == "Red" then
    -- Le contrôleur natif impose la phase rouge au gameplay concerné.
end
```

Ces attributs décrivent l’état général de l’événement, indépendamment d’un œuf précis.

## 6. Conditions spatiales du prompt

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

Roblox rend le prompt utilisable lorsque le joueur se trouve dans `MaxActivationDistance`, soit **8 studs**, que le prompt est activé et que les conditions de zone sont remplies. `RequiresLineOfSight = false` signifie qu’aucune ligne de vue directe n’est exigée par le prompt lui-même.

## 7. Le prompt natif et son callback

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

Après déclenchement du `ProximityPrompt` par le joueur local, le callback appelle `EggState.CarryFieldEgg(uid, slotKey)`.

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

Le retour est normalisé en un résultat du type « accepté/refusé + raison » par `EggState`.

Contrôles refaits juste avant l’appel :

- le joueur est réellement dans la zone gameplay ;
- le record existe encore ;
- son état est `Slot` ou `Dropped` ;
- la distance 3D jusqu’à la position vivante est au plus 8 studs ;
- la clé de première zone est présente si elle est requise.

> La prise normale ne passe pas par un `FireServer`. Elle utilise `AskFieldEggCarry:InvokeServer`. Le serveur décide ensuite si le port est valide.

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

Le retour de `InvokeServer` n’est pas l’état de port répliqué. Le port observable par les contrôleurs commence lorsque `FieldEggCarry` met à jour `EggState` et déclenche `CarryChanged`.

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

Cette réécriture explique le contrat sans prétendre remplacer le branchement serveur absent de la copie client.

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

Ces événements décrivent uniquement l’interaction native de la garde. Ils n’attribuent pas l’œuf au joueur.

Le résultat autoritaire d’un coup de garde revient par les changements `EggWorld` : l’œuf peut devenir `Dropped`, `GuardCarried` ou réapparaître dans son nid. Le détail de la validation serveur de `ForestStrike` n’est pas visible côté client.

## 13. Course de retour et perte du port

Une fois `CarryChanged(IsCarrying = true)` reçu, le joueur contrôle normalement son personnage et doit revenir du côté sûr de `SeparationLine`. Le jeu applique en parallèle les effets de course, la règle de vitesse associée au port et la poursuite de la garde.

Les contrôleurs natifs réagissent aux événements suivants :

- `CarryChanged` — début ou fin du port ;
- `FieldShifted` — nouvel état ou nouvelle position du record ;
- `FieldGone` — retrait du record du terrain ;
- `FieldClaimed` — verdict de réclamation ;
- `OwnerRefreshed` — inventaire propriétaire mis à jour.

Si le joueur est frappé, meurt, quitte, demande un lâcher ou sort des limites, le serveur peut interrompre le port avec l’une des raisons définies dans `AreaEggDropReason`. Le record peut alors passer à `Dropped`, `GuardCarried` ou revenir à `Slot`. Les contrôleurs locaux ne choisissent pas ce résultat : ils affichent l’état envoyé par le serveur.

## 14. Comment l’œuf devient réellement « volé »

Le client ne possède aucune fonction locale qui décrète définitivement « cet œuf appartient maintenant au joueur ». La séquence observable est :

1. le joueur porte l’UID autorisé ;
2. il franchit `SeparationLine` vers la zone sûre ;
3. le serveur retire le port ;
4. le serveur envoie `FieldEggRedeemVerdict` et/ou met à jour les œufs du propriétaire avec `OwnerShifted` ;
5. `EggState` déclenche `FieldClaimed` et `OwnerRefreshed` ;
6. `EggState` actualise son cache d’œufs possédés et les contrôleurs d’interface présentent le résultat.

`FieldEggRedeemVerdict` contient les informations de présentation (`AssetCategory`, nom, rareté, couleur, position), mais pas nécessairement l’UID. Il sert notamment au toast et aux effets de réussite.

### État propriétaire observable côté client

Après `OwnerShifted`, le client peut retrouver l’UID attribué dans :

```lua
EggState.ReadOwnedEgg(localUserId, uid)
Save.Peek().EggInventory[uid]
un Tool d’œuf possédant ce même UID
```

Le verdict visuel et la mise à jour propriétaire sont deux messages distincts : le premier présente la réussite, le second synchronise la possession.

## 15. Inventaire complet des appels réseau du parcours

### Fonctions appelées par le client

| RemoteFunction | Charge utile | Usage |
|---|---|---|
| `EggWorld.AskFieldEggSnapshot` | aucune | Synchroniser l’ensemble des œufs de terrain. |
| `EggWorld.AskFieldEggCarry` | `{Uid, FirstAreaSlotKey?}` | Demander de porter l’œuf. Appel central du vol. |
| `EggWorld.AskFieldEggDrop` | `{Reason}` | Demander volontairement de lâcher l’œuf. |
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
| `Humanoid` joueur | outils équipés | `CarryRunBackEffects` | `UnequipTools()` à la prise. |
| UI locale | visibilité | `HiddenUIHandler` | Présentation de course avec l’œuf. |
| garde | `GuardState` | `GuardComponent` | Sommeil/réveil/poursuite/récupération/retour. |
| garde | `Sleeping`, `TargetPlayer`, `WakeTargetPlayer`, `AreaId` | `GuardComponent` | Synchronisation de la poursuite. |
| `Humanoid` garde | `WalkSpeed` | `GuardComponent` | Vitesse propre de la garde. |
| racine garde | `Anchored`, vitesse physique | `GuardComponent` | Transitions et récupération. |
| clone visuel garde | `LocalTransparencyModifier`, `CanCollide`, `CanQuery`, `CanTouch` | `ForestGuardRuntime` | Remplacer/masquer la présentation locale authored sans changer l’autorité serveur. |
| effets de garde | `Enabled` des ParticleEmitter/Beam/Trail/BillboardGui | `ForestGuardRuntime` | Présentation locale. |
| `Workspace` | `RLGL_Giant`, `RLGL_Light` | contrôleur Red Light / Green Light | Publier l’état global de l’événement. |

Les changements de record vers `Carried`, `Dropped`, `GuardCarried` ou `Claimed` viennent du serveur.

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

### 17.2 `ControleurOeufsDeZone` — création et callback du prompt

```lua
local function creerPromptDeVol(record, parentDuPrompt)
    local prompt = Instance.new("ProximityPrompt")
    prompt.Name = "CarryAreaEgg"
    prompt.ActionText = "Steal"
    prompt.ObjectText = "Egg"
    prompt.MaxActivationDistance = 8
    prompt.HoldDuration = workspace:GetAttribute("FastEggPickupTime") and 0.25 or 1.2
    prompt.RequiresLineOfSight = false
    prompt.Style = Enum.ProximityPromptStyle.Custom
    prompt.Parent = parentDuPrompt

    -- L’activation dépend de la position du joueur, des barrières de zone,
    -- de son état de piège et de l’état courant du record.
    mettreAJourActivationDuPrompt(prompt, record)

    prompt.Triggered:Connect(function(joueur)
        if joueur ~= Players.LocalPlayer then
            return
        end

        -- Un consommable de mutation équipé bloque cette interaction native.
        if outilEquipeEstUnConsommableDeMutation() then
            return
        end

        local cleNid = nil
        if IdentiteNids.RessembleAUnUidDePremiereZone(record.Uid) then
            cleNid = IdentiteNids.FormerCle(record.AreaId, record.NestId)
        end

        -- Le serveur conserve l’autorité sur l’acceptation du port.
        EtatOeufsClient.DemanderDePorter(record.Uid, cleNid)
    end)

    return prompt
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
| Le toast apparaît mais l’inventaire ne change pas | Vérifier `OwnerShifted`, `ReadOwnedEgg`, `Save.EggInventory` et le Tool UID. Le toast et la synchronisation propriétaire sont distincts. |
| Le joueur court à une vitesse inattendue | Inspecter `WalkSpeedGovernor`: base, modifiers, overrides, caps et source liée au port. |
| La garde ne poursuit pas | Vérifier `AreaId`, `CarrierUserId`, UID, `GuardState`, activation `GuardPatrol` et côté de la ligne. |
| Le mouvement s’arrête sans raison | Vérifier `RLGL_Light == "Red"`, l’existence du `Humanoid`, les effets de contrôle et l’état du personnage. |

## 19. Invariants du fonctionnement natif

1. Toujours suivre l’UID, jamais seulement le nom ou la catégorie.
2. Ne demander le port qu’à 8 studs maximum et dans la zone gameplay.
3. Utiliser `AskFieldEggCarry:InvokeServer`, pas un faux événement de succès.
4. Considérer `CarryChanged` comme la notification répliquée du port effectif.
5. Ne jamais écrire localement `State = "Claimed"`.
6. Confirmer par l’inventaire propriétaire après le franchissement sûr.
7. Nettoyer les effets et les règles de vitesse lorsque le port s’arrête.
8. Continuer à respecter les gardes, chutes, changements d’état et le feu rouge.
9. Garder les `FireServer` de garde dans leur rôle natif ; ils ne servent pas à accorder l’œuf.
10. Considérer les détails internes de validation serveur comme inconnus tant que les scripts serveur ne sont pas disponibles.

## 20. Conclusion

Un vol réussi n’est pas seulement un clic sur un prompt. C’est une transaction autoritaire en plusieurs étapes : position valide, demande de port, réplication du bon UID, course sous contraintes de vitesse et de garde, franchissement vers la zone sûre, verdict serveur, puis apparition réelle dans l’inventaire.
