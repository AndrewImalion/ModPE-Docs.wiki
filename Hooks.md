###### This is a detailed documentation of all the hooks available in ModPE
***
###attackHook
```
function attackHook(attacker, victim) { }
```
* No information available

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
* No information available

###destroyBlock
```
function destroyBlock(x, y, z, side) { }
```
* No information available

###entityAddedHook
```
function entityAddedHook(entity) { }
```
* No information available

###entityRemovedHook
```
function entityRemovedHook(entity) { }
```
* No information available

###leaveGame
```
function leaveGame() { }
```
* No information available

###levelEventHook
```
function levelEventHook(player, eventType, x, y, z, data) { }
```
* No information available

###modTick
```
function modTick() { }
```
* No information available

###newLevel
```
function newLevel(hasLevel) { }
```
* No information available

###newLevel
```
function newLevel(hasLevel) { }
```
* No information available

###procCmd
```
function procCmd(cmd) { }
```
* No information available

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
* No information available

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