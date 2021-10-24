
# BossController

![BossController](https://user-images.githubusercontent.com/21203171/134858365-3f192eca-062c-4a51-80db-8c25d38e70f5.png)

## Export Properties

|Property|Type|Description|
|---|---|---|
|`_managed_entities`|`Array` of `NodePath`|Array of path to entities loaded on initialization|
|`automatic_boss_bar`|`bool`|If true, boss bar will automatically be updated based of Entity health|

## Properties

|Property|Type|Description|
|---|---|---|
|`difficulty_scale`|`int`| Currently not implemented.|
|`managed_entities`|`Array` of `Entity`|Contains all entities managed by controller|

## Signals

|Signal Name|Parameters|Description|
|---|---|---|
|`all_entities_killed`|`last_killer`|Triggers when all entities associated with controller are killed|
|`entity_killed`|`killer`, `entity`|Triggers when a single entity associated with controller is killed|
|`entity_damaged`|`damager`, `entity`|Triggers when a single entity associated with the controller is damaged|
|`stage_changed`|`new_stage`|Triggers when `set_stage` is called|

## Functions

|Function|Description|
|---|---|
|`set_stage(new_stage)`|Sets the current stage|
|`get_stage() -> int`|Gets the current stage|
|`get_difficulty_scale() -> int`|Returns a int of the current difficulty|
|`boss_bar_set_max_hp(max_hp)`|Sets the max_hp value on the boss bar|
|`boss_bar_set_current_hp(current_hp)`|Sets the current_hp value on the boss bar|
|`boss_bar_show()`|Makes the boss bar visible|
|`boss_bar_hide()`|Makes the boss bar no longer visible|