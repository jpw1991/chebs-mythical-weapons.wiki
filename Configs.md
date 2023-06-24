# Configs

## ChebsSwordInTheStone (Client)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `RadeonFriendly` | ONLY set this to true if you have graphical issues with the mod. It will disable all particle effects for the mod's prefabs which seem to give users with Radeon cards trouble for unknown reasons. If you have problems with lag it might also help to switchthis setting on. | `Setting type: Boolean` | `Default value: false` |
| `ShowMapMarker` | Whether a Sword in the Stone will appear on the map or not (currently not working, will fix soon). | `Setting type: Boolean` | `Default value: true` |
| `MapMarker` | The type of map marker shown for the Sword in the Stone. | `Setting type: PinType` | `Default value: Boss` |

## ChebsSwordInTheStone (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `SwordInTheStoneQuantity` | The amount of Sword in the Stone locations in the world. | `Setting type: Int32` | `Default value: 30` |
| `SwordInTheStoneLocationBiome` | The biome in which a Sword in the Stone can appear. | `Setting type: Biome` | `Default value: Meadows` |
| `SwordSkillRequired` | The sword skill required to take Excalibur out of the stone. | `Setting type: Int32` | `Default value: 100` |
