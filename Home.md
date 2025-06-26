Welcome to the I Will Take These Items wiki!

Here, learn how to config the mod !

## Entries

| Name                | Type        | Description                                                                                                                                             | Default            |
|---------------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| weaponInOffHand     | Boolean     | Should the zombie have your best item in his off hand too ?                                                                                             | `true`|
| setPlayerHead       | Boolean     | Should the zombie wear the player head on his head ? Avoid him to burn.                                                                                 | `true`               |
| setUserName         | Boolean     | Should the zombie be named like the dead player ?                                                                                                       | `true`               |
| useCustomEntityType | Boolean     | Should the entity change depending of the way the player died ? Custom entity types defined under.                                                      | `true`               |
| customEntityTypes   | List of Map | Which entity should be created depending of the damage source. First parameter is the damagesource location and the second is the entity type location. | `See default config` |


### Default config page

```json
{
  "weaponInOffHand": true,
  "useCustomEntityType": true,
  "setPlayerHead": true,
  "customEntityTypes": [
    [
      "minecraft:drown",
      "minecraft:drowned"
    ],
    [
      "minecraft:hot_floor",
      "minecraft:magma_cube"
    ],
    [
      "minecraft:arrow",
      "minecraft:skeleton"
    ]
  ]
}
```
