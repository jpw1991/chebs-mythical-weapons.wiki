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
| `ProjectileGravity` | Replace projectile gravity for projectiles leaving the bow to manipulate the drop. For an arrow that flies straight and true, use 0; for default arrow behaviour, use 5. This, along with projectile velocity, influences the drop of the arrow as it flies. | `Setting type: Single` | `Default value: 5` |
| `ProjectileVelocity` | Bow's projectile velocity value. This is the speed of the projectile when it leaves the bow. This, along with projectile gravity, influences the drop of the arrow as it flies. | `Setting type: Single` | `Default value: 60` |
| `ProjectileVelocityMin` | Bow's projectile velocity min value (I don't know what this does). | `Setting type: Single` | `Default value: 2` |
| `ProjectileAccuracy` | Bow's projectile accuracy value (I don't know what this does). | `Setting type: Single` | `Default value: 0` |
| `ProjectileAccuracyMin` | Bow's projectile accuracy min value (I don't know what this does). | `Setting type: Single` | `Default value: 20` |

## ApolloStatueLocation (Client)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `MapMarker` | The type of map marker shown (set to None to disable). | `Setting type: PinType` | `Default value: Boss` |

## ApolloStatueLocation (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `ApolloBowQuantity` | The amount of Statue of Apollo locations in the world. | `Setting type: Int32` | `Default value: 30` |
| `ApolloBowLocationBiome` | The biome in which a Statue of Apollo can appear. | `Setting type: Biome` | `Default value: Meadows` |
| `BowSkillRequired` | The bow skill required to take Apollo's Bow from the statue. | `Setting type: Int32` | `Default value: 100` |

## BladeOfOlympusItem (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `CraftingStation` | Crafting station where it's available | `Setting type: CraftingTable` | `Default value: BlackForge` |
| `CraftingStationLevel` | Crafting station level required to craft | `Setting type: Int32` | `Default value: 1` |
| `CraftingCosts` | Materials needed to craft it. None or Blank will use Default settings. | `Setting type: String` | `Default value: Flametal:20,Silver:20,BlackMetal:20,FineWood:20` |
| `CraftingWeatherCondition` | The weather event required to forge the blade. Set to None to craft under any weather conditions. | `Setting type: Env` | `Default value: Nofogts` |
| `Knockback` | BladeOfOlympus's base knockback value. | `Setting type: Single` | `Default value: 50` |
| `BackstabBonus` | BladeOfOlympus's base backstab value. | `Setting type: Single` | `Default value: 3` |
| `SlashDamage` | BladeOfOlympus's base slash damage value. | `Setting type: Single` | `Default value: 100` |
| `LightningDamage` | BladeOfOlympus's base spirit damage value. | `Setting type: Single` | `Default value: 50` |
| `BonusSlashDamagePerLevel` | BladeOfOlympus's slash damage increase per level. | `Setting type: Single` | `Default value: 20` |
| `BonusLightningDamagePerLevel` | BladeOfOlympus's spirit damage increase per level. | `Setting type: Single` | `Default value: 0` |
| `BlockPower` | BladeOfOlympus's base blocking power. | `Setting type: Single` | `Default value: 43` |
| `BlockPowerPerLevel` | BladeOfOlympus's blocking power increase per level. | `Setting type: Single` | `Default value: 0` |
| `DeflectionForce` | BladeOfOlympus's base deflection force. | `Setting type: Single` | `Default value: 43` |
| `DeflectionForcePerLevel` | BladeOfOlympus's deflection force increase per level. | `Setting type: Single` | `Default value: 0` |

## ChebsMythicalWeapons (Client)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `RadeonFriendly` | ONLY set this to true if you have graphical issues with the mod. It will disable all particle effects for the mod's prefabs which seem to give users with Radeon cards trouble for unknown reasons. If you have problems with lag it might also help to switchthis setting on. | `Setting type: Boolean` | `Default value: false` |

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

## GreatswordOfOlympusItem (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `CraftingStation` | Crafting station where it's available | `Setting type: CraftingTable` | `Default value: BlackForge` |
| `CraftingStationLevel` | Crafting station level required to craft | `Setting type: Int32` | `Default value: 1` |
| `CraftingCosts` | Materials needed to craft it. None or Blank will use Default settings. | `Setting type: String` | `Default value: Flametal:20,Silver:20,BlackMetal:20,FineWood:20` |
| `CraftingWeatherCondition` | The weather event required to forge the greatsword. Set to None to craft under any weather conditions. | `Setting type: Env` | `Default value: Nofogts` |
| `Knockback` | GreatswordOfOlympus's base knockback value. | `Setting type: Single` | `Default value: 75` |
| `BackstabBonus` | GreatswordOfOlympus's base backstab value. | `Setting type: Single` | `Default value: 3` |
| `SlashDamage` | GreatswordOfOlympus's base slash damage value. | `Setting type: Single` | `Default value: 140` |
| `LightningDamage` | GreatswordOfOlympus's base spirit damage value. | `Setting type: Single` | `Default value: 50` |
| `BonusSlashDamagePerLevel` | GreatswordOfOlympus's slash damage increase per level. | `Setting type: Single` | `Default value: 25` |
| `BonusLightningDamagePerLevel` | GreatswordOfOlympus's spirit damage increase per level. | `Setting type: Single` | `Default value: 0` |
| `BlockPower` | GreatswordOfOlympus's base blocking power. | `Setting type: Single` | `Default value: 86` |
| `BlockPowerPerLevel` | GreatswordOfOlympus's blocking power increase per level. | `Setting type: Single` | `Default value: 0` |
| `DeflectionForce` | GreatswordOfOlympus's base deflection force. | `Setting type: Single` | `Default value: 86` |
| `DeflectionForcePerLevel` | GreatswordOfOlympus's deflection force increase per level. | `Setting type: Single` | `Default value: 0` |

## JoyceItem (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `CraftingStation` | Crafting station where it's available | `Setting type: CraftingTable` | `Default value: BlackForge` |
| `Knockback` | Joyce's base knockback value. | `Setting type: Single` | `Default value: 50` |
| `BackstabBonus` | Joyce's base backstab value. | `Setting type: Single` | `Default value: 3` |
| `SlashDamage` | Joyce's base slash damage value. | `Setting type: Single` | `Default value: 100` |
| `FireDamage` | Joyce's base spirit damage value. | `Setting type: Single` | `Default value: 50` |
| `ChopDamage` | Joyce's base chop damage value. | `Setting type: Single` | `Default value: 100` |
| `BonusSlashDamagePerLevel` | Joyce's slash damage increase per level. | `Setting type: Single` | `Default value: 20` |
| `BonusFireDamagePerLevel` | Joyce's spirit damage increase per level. | `Setting type: Single` | `Default value: 0` |
| `BonusChopDamagePerLevel` | Joyce's chop damage increase per level. | `Setting type: Single` | `Default value: 20` |
| `BlockPower` | Joyce's base blocking power. | `Setting type: Single` | `Default value: 43` |
| `BlockPowerPerLevel` | Joyce's blocking power increase per level. | `Setting type: Single` | `Default value: 0` |
| `DeflectionForce` | Joyce's base deflection force. | `Setting type: Single` | `Default value: 43` |
| `DeflectionForcePerLevel` | Joyce's deflection force increase per level. | `Setting type: Single` | `Default value: 0` |
| `ToolTier` | Joyce's tool tier level (determines what can be cut eg. 4 = black metal axe). | `Setting type: Int32` | `Default value: 4` |

## MinotaurCreature (Client)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `MapMarker` | The type of map marker shown for the minotaur (set to None to disable). | `Setting type: PinType` | `Default value: Boss` |

## MinotaurCreature (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `Faction` | The faction of the character. | `Setting type: Faction` | `Default value: PlainsMonsters` |
| `SpawnChance` | The chance of spawning the creature. | `Setting type: Single` | `Default value: 1` |
| `SpawnInterval` | The interval between creature spawns. | `Setting type: Single` | `Default value: 1` |
| `SpawnDistance` | The distance at which the creature can spawn. | `Setting type: Single` | `Default value: 1` |
| `MaxSpawned` | The maximum number of creatures that can be spawned. | `Setting type: Int32` | `Default value: 1` |
| `Biome` | The biome where the creature spawns. | `Setting type: Biome` | `Default value: Plains` |
| `Health` | The health of the creature. | `Setting type: Single` | `Default value: 2500` |

## SunArrowItem (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `CraftingStation` | Crafting station where it's available | `Setting type: CraftingTable` | `Default value: Forge` |
| `CraftingStationLevel` | Crafting station level required to craft | `Setting type: Int32` | `Default value: 1` |
| `CraftingCosts` | Materials needed to craft it. None or Blank will use Default settings. | `Setting type: String` | `Default value: Flametal:2,FineWood:20` |
| `Knockback` | Bow's base knockback value. | `Setting type: Single` | `Default value: 35` |
| `PiercingDamage` | Base piercing damage value. | `Setting type: Single` | `Default value: 95` |
| `FireDamage` | Base fire damage value. | `Setting type: Single` | `Default value: 5` |

## SwordInTheStoneLocation (Client)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `MapMarker` | The type of map marker shown (set to None to disable). | `Setting type: PinType` | `Default value: Boss` |

## SwordInTheStoneLocation (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `Quantity` | The amount of Sword in the Stone locations in the world. | `Setting type: Int32` | `Default value: 30` |
| `Biome` | The biome in which a Sword in the Stone can appear. | `Setting type: Biome` | `Default value: Meadows` |
| `SwordSkillRequired` | The sword skill required to take Excalibur out of the stone. | `Setting type: Int32` | `Default value: 100` |


