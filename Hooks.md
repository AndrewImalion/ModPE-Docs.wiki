###### This is a detailed documentation of all the hooks available in ModPE
***
###attackHook
```
function attackHook(attacker, victim) { }
```
* Called when an entity is attacked.
* `attacker`: The entity who attacked.
* `victim`: The entity who got attacked.

###blockEventHook
```
function blockEventHook(x, y, z, type, data) { }
```
* No information available

###chatReceiveHook
```
function chatReceiveHook(str, sender) { }
```
* No information available

###deathHook
```
function deathHook(attacker, victim) { }
```
* Called when an entity dies.
* `attacker`: The entity who killed.
* `victim`: The entity who died.

###destroyBlock
```
function destroyBlock(x, y, z, side) { }
```
* Called when a block is destroyed.
* `x, y, z`: The coordinates of the destroyed block.
* `side`: The side in which the block is destroyed.
* __Note:__ When this function is called, the block is ABOUT to be destroyed. After this function is called, the block will be destroyed.

###entityAddedHook
```
function entityAddedHook(entity) { }
```
* Called when an entity is added to the game.
* `entity`: The entity.

###entityRemovedHook
```
function entityRemovedHook(entity) { }
```
* Called when an entity is removed from the world.
* `entity`: The entity.

###leaveGame
```
function leaveGame() { }
```
* Called when the user exits a world.

###levelEventHook
```
function levelEventHook(player, eventType, x, y, z, data) { }
```
* No information available

###modTick
```
function modTick() { }
```
* Called every game tick. A game tick is 1/20 of a second. (Called 20 times in a second.)

###newLevel
```
function newLevel(hasLevel) { }
```
* Called when the user starts loading a level.
* `hasLevel`: ?

###procCmd
```
function procCmd(cmd) { }
```
* Called when a command is entered. (Chat text with "/" prefix.)
* `cmd`: The command, with arguments and "/" omitted.

###selectLevelHook
```
function selectLevelHook() { }
```
* No information available

###serverMessageReceiveHook
```
function serverMessageReceiveHook(str) { }
```
* No information available

###startDestroyBlock
```
function startDestroyBlock(x, y, z, side) { }
```
* No information available

###useItem
```
function useItem(x, y, z, itemId, blockId, side, itemDamage, blockDamage) { }
```
* Called when a block is tapped.
* `x, y, z`: The coordinates of the block tapped.
* `itemId`: The ID of the item held by the player.
* `blockId`: The ID of the block tapped.
* `side`: Side of the block tapped.
* `itemDamage`: Damage value of the item held.
* `blockDamage`: Damage value of the block tapped.

***

```
attackHook(attacker, victim);
blockEventHook(x, y, z, type, data);
chatReceiveHook(str, sender);
deathHook(attacker, victim);
destroyBlock(x, y, z, side);
entityAddedHook(entity);
entityRemovedHook(entity);
leaveGame();
levelEventHook(player, eventType, x, y, z, data);
modTick();
newLevel(hasLevel);
procCmd(cmd);
selectLevelHook();
serverMessageReceiveHook(str);
startDestroyBlock(x, y, z, side);
useItem(x, y, z, itemId, blockId, side, itemDamage, blockDamage);
```