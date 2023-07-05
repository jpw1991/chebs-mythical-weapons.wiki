# Configs

## ApolloBowItem (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `Knockback` | Bow's base knockback value. | `Setting type: Single` | `Default value: 35` |
| `BackstabBonus` | Bow's base backstab value. | `Setting type: Single` | `Default value: 3` |
| `PiercingDamage` | Bow's base piercing damage value. | `Setting type: Single` | `Default value: 80` |
| `FireDamage` | Bow's base fire damage value. | `Setting type: Single` | `Default value: 40` |
| `BonusPiercingDamagePerLevel` | Bow's piercing damage increase per level. | `Setting type: Single` | `Default value: 10` |
| `BonusFireDamagePerLevel` | Bow's fire damage increase per level. | `Setting type: Single` | `Default value: 0` |

## ChebsMythicalWeapons (Client)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `RadeonFriendly` | ONLY set this to true if you have graphical issues with the mod. It will disable all particle effects for the mod's prefabs which seem to give users with Radeon cards trouble for unknown reasons. If you have problems with lag it might also help to switchthis setting on. | `Setting type: Boolean` | `Default value: false` |
| `ShowMapMarker` | Whether a Sword in the Stone will appear on the map or not. | `Setting type: Boolean` | `Default value: true` |
| `MapMarker` | The type of map marker shown for the Sword in the Stone. | `Setting type: PinType` | `Default value: Boss` |
| `ApolloBowShowMapMarker` | Whether a Statue of Apollo will appear on the map or not. | `Setting type: Boolean` | `Default value: true` |
| `ApolloBowMapMarker` | The type of map marker shown for the Statue of Apollo. | `Setting type: PinType` | `Default value: Boss` |

## ChebsMythicalWeapons (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `SwordInTheStoneQuantity` | The amount of Sword in the Stone locations in the world. | `Setting type: Int32` | `Default value: 30` |
| `SwordInTheStoneLocationBiome` | The biome in which a Sword in the Stone can appear. | `Setting type: Biome` | `Default value: Meadows` |
| `SwordSkillRequired` | The sword skill required to take Excalibur out of the stone. | `Setting type: Int32` | `Default value: 100` |
| `ApolloBowQuantity` | The amount of Statue of Apollo locations in the world. | `Setting type: Int32` | `Default value: 30` |
| `ApolloBowLocationBiome` | The biome in which a Statue of Apollo can appear. | `Setting type: Biome` | `Default value: Meadows` |
| `BowSkillRequired` | The bow skill required to take Apollo's Bow from the statue. | `Setting type: Int32` | `Default value: 100` |

## ExcaliburItem (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `Knockback` | Excalibur's base knockback value. | `Setting type: Single` | `Default value: 50` |
| `BackstabBonus` | Excalibur's base backstab value. | `Setting type: Single` | `Default value: 3` |
| `SlashDamage` | Excalibur's base slash damage value. | `Setting type: Single` | `Default value: 100` |
| `SpiritDamage` | Excalibur's base spirit damage value. | `Setting type: Single` | `Default value: 50` |
| `BonusSlashDamagePerLevel` | Excalibur's slash damage increase per level. | `Setting type: Single` | `Default value: 20` |
| `BonusSpiritDamagePerLevel` | Excalibur's spirit damage increase per level. | `Setting type: Single` | `Default value: 0` |
| `BlockPower` | Excalibur's base blocking power. | `Setting type: Single` | `Default value: 43` |
| `BlockPowerPerLevel` | Excalibur's blocking power increase per level. | `Setting type: Single` | `Default value: 0` |
| `DeflectionForce` | Excalibur's base deflection force. | `Setting type: Single` | `Default value: 43` |
| `DeflectionForcePerLevel` | Excalibur's deflection force increase per level. | `Setting type: Single` | `Default value: 0` |

## SunArrowItem (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `CraftingStation` | Crafting station where it's available | `Setting type: CraftingTable` | `Default value: Forge` |
| `CraftingStationLevel` | Crafting station level required to craft | `Setting type: Int32` | `Default value: 1` |
| `CraftingCosts` | Materials needed to craft it. None or Blank will use Default settings. | `Setting type: String` | `Default value: Flametal:2,FineWood:20` |
| `Knockback` | Bow's base knockback value. | `Setting type: Single` | `Default value: 35` |
| `PiercingDamage` | Base piercing damage value. | `Setting type: Single` | `Default value: 95` |
| `FireDamage` | Base fire damage value. | `Setting type: Single` | `Default value: 5` |
