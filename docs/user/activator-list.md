---
authors:
- phanisment
---

This is list of Activator or you can say it Event to Trigger MythicMobs skill.

Configuration Example:
```yaml
Example_Item:
  Id: STICK
  Abilities:
  - skill: SummonSkeleton
    activator: LEFT_CLICK
```

NBT/Command Example:
```mcfunction 
give @s stick[minecraft:custom_data={
  ItemCaster: {
    abilities: [
      {
        skill: "SummonSkeleton",
        activator: "LEFT_CLICK"
      }
    ]
  }
}]
```

| Name                             | Description                                                                                                                                    |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `LEFT_CLICK`                     | Triggered when the player hand is swing.                                                                                                       |
| `RIGHT_CLICK`                    | Triggered when the player right-clicks (air or block).                                                                                         |
| `INTERACT_ENTITY`                | Triggered when the player interacts with an entity.                                                                                            |
| `DROP`                           | Triggered when the player drops the item.                                                                                                      |
| `PICKUP`                         | Triggered when the player picks up the item.                                                                                                   |
| `PICKUP_EXP`                     | Triggered when the player picks up the xp.                                                                                                     |
| `DAMAGED`                        | Triggered when the player takes damage.                                                                                                        |
| `DAMAGED_BY_BLOCK_EXPLOSION`     | Triggered when the player damaged by block explosion.                                                                                          |
| `DAMAGED_BY_CAMPFIRE`            | Triggered when the player damaged by campfire.                                                                                                 |
| `DAMAGED_BY_CONTACT`             | Triggered when the player damaged by contact.                                                                                                  |
| `DAMAGED_BY_CRAMMING`            | Triggered when the player damaged by cramming.                                                                                                 |
| `DAMAGED_BY_CUSTOM`              | Triggered when the player damaged by custom.                                                                                                   |
| `DAMAGED_BY_DRAGON_BREATH`       | Triggered when the player damaged by dragon breath.                                                                                            |
| `DAMAGED_BY_DROWNING`            | Triggered when the player damaged by drowning.                                                                                                 |
| `DAMAGED_BY_ENTITY_ATTACK`       | Triggered when the player damaged by entity attack.                                                                                            |
| `DAMAGED_BY_ENTITY_EXPLOSION`    | Triggered when the player damaged by entity explosion.                                                                                         |
| `DAMAGED_BY_ENTITY_SWEEP_ATTACK` | Triggered when the player damaged by sweep attack.                                                                                             |
| `DAMAGED_BY_FALL`                | Triggered when the player damaged by fall.                                                                                                     |
| `DAMAGED_BY_FALLING_BLOCK`       | Triggered when the player damaged by falling block.                                                                                            |
| `DAMAGED_BY_FIRE`                | Triggered when the player damaged by fire.                                                                                                     |
| `DAMAGED_BY_FIRE_TICK`           | Triggered when the player damaged by fire tick.                                                                                                |
| `DAMAGED_BY_FLY_INTO_WALL`       | Triggered when the player damaged by fly into wall.                                                                                            |
| `DAMAGED_BY_FREEZE`              | Triggered when the player damaged by freeze.                                                                                                   |
| `DAMAGED_BY_HOT_FLOOR`           | Triggered when the player damaged by hot floor.                                                                                                |
| `DAMAGED_BY_KILL`                | Triggered when the player damaged by kill.                                                                                                     |
| `DAMAGED_BY_LAVA`                | Triggered when the player damaged by lava.                                                                                                     |
| `DAMAGED_BY_LIGHTNING`           | Triggered when the player damaged by lightning.                                                                                                |
| `DAMAGED_BY_MAGIC`               | Triggered when the player damaged by magic.                                                                                                    |
| `DAMAGED_BY_POISON`              | Triggered when the player damaged by poison.                                                                                                   |
| `DAMAGED_BY_PROJECTILE`          | Triggered when the player damaged by projectile.                                                                                               |
| `DAMAGED_BY_SONIC_BOOM`          | Triggered when the player damaged by sonic boom.                                                                                               |
| `DAMAGED_BY_STARVATION`          | Triggered when the player damaged by starvation.                                                                                               |
| `DAMAGED_BY_SUFFOCATION`         | Triggered when the player damaged by suffocation.                                                                                              |
| `DAMAGED_BY_SUICIDE`             | Triggered when the player damaged by suicide.                                                                                                  |
| `DAMAGED_BY_THORNS`              | Triggered when the player damaged by thorns.                                                                                                   |
| `DAMAGED_BY_VOID`                | Triggered when the player damaged by void.                                                                                                     |
| `DAMAGED_BY_WITHER`              | Triggered when the player damaged by wither.                                                                                                   |
| `DAMAGED_BY_WORLD_BORDER`        | Triggered when the player damaged by world border.                                                                                             |
| `ATTACK`                         | Triggered when the player attacks an entity.                                                                                                   |
| `TOGGLE_SNEAK`                   | Triggered when the player toggles sneaking (on/off).                                                                                           |
| `SNEAK`                          | Triggered when the player starts sneaking.                                                                                                     |
| `UNSNEAK`                        | Triggered when the player stops sneaking.                                                                                                      |
| `SHIELD_DISABLED`                | Triggered when the player's shield is disabled (e.g., by an axe attack).                                                                       |
| `STOP_USE_ITEM`                  | Triggered when the player stops using the held item (e.g., releasing a bow or stopping shield blocking).                                       |
| `CONSUME`                        | Triggered when the item is consumed (e.g., food or potion).                                                                                    |
| `BOW_SHOOT`                      | Triggered when the player shoots a bow.                                                                                                        |
| `DEATH`                          | Triggered when the player dies.                                                                                                                |
| `LOGIN`                          | Triggered when the player logs in.                                                                                                             |
| `QUIT`                           | Triggered when the player quits the game.                                                                                                      |
| `CHANGE_SLOT`                    | Triggered when the player changes the held item slot.                                                                                          |
| `CHANGE_WORLD`                   | Triggered when the player change dimension/world.                                                                                              |
| `ITEM_BREAK`                     | Triggered when the item breaks due to durability.                                                                                              |
| `FISHING`                        | Triggered when the player uses a fishing rod.                                                                                                  |
| `FISH_BITE`                      | Triggered when a fish bites the fishing hook and the bobber is ready to be reeled in.                                                          |
| `FISH_CAUGHT_ENTITY`             | Triggered when the player catches or hooks an entity using a fishing rod.                                                                      |
| `FISH_CAUGHT_FISH`               | Triggered when the player successfully catches a fish or other fishing loot.                                                                   |
| `FISH_FAILED_ATTEMPT`            | Triggered when the player fails to catch a fish after a bite.                                                                                  |
| `FISH_FISHING`                   | Triggered when the player casts a fishing rod.                                                                                                 |
| `FISH_IN_GROUND`                 | Triggered when the fishing hook lands or gets stuck in the ground.                                                                             |
| `FISH_REEL_IN`                   | Triggered when the player reels in the fishing rod without successfully catching anything.                                                     |
| `TOGGLE_SPRINT`                  | Triggered when the player toggles sprinting (on/off).                                                                                          |
| `SPRINT`                         | Triggered when the player starts sprinting.                                                                                                    |
| `UNSPRINT`                       | Triggered when the player stops sprinting.                                                                                                     |
| `BLOCK_PLACE`                    | Triggered when the player places a block.                                                                                                      |
| `BLOCK_BREAK`                    | Triggered when the player breaks a block.                                                                                                      |
| `BLOCK_DAMAGED`                  | Triggered when the player starts damaging a block.                                                                                             |
| `BLOCK_STOP_DAMAGED`             | Triggered when the player stops damaging a block.                                                                                              |
| `ARMOR_CHANGE`                   | Triggered when the player equips, unequips, or changes an armor piece.                                                                         |
| `ELYRA_BOOST`                    | Triggered when the player receives an Elytra boost (e.g., using a firework rocket while gliding).                                              |
| `TELEPORT`                       | Triggered when the player teleports.                                                                                                           |
| `TELEPORTED_BY_COMMAND`          | Triggered when the player teleports using a command.                                                                                           |
| `TELEPORTED_BY_DISMOUNT`         | Triggered when the player is teleported after dismounting an entity.                                                                           |
| `TELEPORTED_BY_END_GATEWAY`      | Triggered when the player teleports through an End Gateway.                                                                                    |
| `TELEPORTED_BY_END_PORTAL`       | Triggered when the player enters an End Portal.                                                                                                |
| `TELEPORTED_BY_ENDER_PEARL`      | Triggered when the player teleports using an Ender Pearl.                                                                                      |
| `TELEPORTED_BY_EXIT_BED`         | Triggered when the player is teleported after leaving a bed.                                                                                   |
| `TELEPORTED_BY_NETHER_PORTAL`    | Triggered when the player travels through a Nether Portal.                                                                                     |
| `TELEPORTED_BY_PLUGIN`           | Triggered when the player is teleported by a plugin.                                                                                           |
| `TELEPORTED_BY_SPECTATE`         | Triggered when the player teleports by switching their spectator target.                                                                       |
| `TELEPORTED_BY_UNKNOWN`          | Triggered when the player is teleported by an unknown or unspecified cause.                                                                    |
| `CHANGE_WORLD`                   | Triggered when the player is changing world or dimension.                                                                                      |
| `TICK`                           | Triggered every tick while the item is in hand.                                                                                                |
| `SIGNAL`                         | Triggered by signal form mechanic [`signal`](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/skills/mechanics/signal) in MythicMobs. |
| `CHANGE_SLOT_0`                  | Triggered when the player hotbar is moved to 0                                                                                                 |
| `CHANGE_SLOT_1`                  | Triggered when the player hotbar is moved to 1                                                                                                 |
| `CHANGE_SLOT_2`                  | Triggered when the player hotbar is moved to 2                                                                                                 |
| `CHANGE_SLOT_3`                  | Triggered when the player hotbar is moved to 3                                                                                                 |
| `CHANGE_SLOT_4`                  | Triggered when the player hotbar is moved to 4                                                                                                 |
| `CHANGE_SLOT_5`                  | Triggered when the player hotbar is moved to 5                                                                                                 |
| `CHANGE_SLOT_6`                  | Triggered when the player hotbar is moved to 6                                                                                                 |
| `CHANGE_SLOT_7`                  | Triggered when the player hotbar is moved to 7                                                                                                 |
| `CHANGE_SLOT_8`                  | Triggered when the player hotbar is moved to 8                                                                                                 |
| `CHANGE_SLOT_9`                  | Triggered when the player hotbar is moved to 9                                                                                                 |
