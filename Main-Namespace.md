###### This is a detailed documentation of the Main Namespace functions
***
###addItemInventory
```
function addItemInventory(id, amount, damage);
```
* This adds the specified amount of the specified item/block to the player's inventory
* The parameters `id` `amount` `damage` accept a number

###bl_setMobSkin
```
function setMobSkin(entity, "image");
```
* This sets the image of the specified entity
* An image found in the assets folder of the Minecraft Pocket Edition archive can be used as the parameter `image`
* If getPlayerEnt is not used, attackHook must be used
* The parameter `entity` accepts a native entity
* The parameter `image` accepts a string

###bl_spawnMob
```
function bl_spawnMob(x, y, z, typeId, "image");
```
* Deprecated (shows toast/clientMessage "Nag: update to Level.spawnMob"), use Level.spawnMob instead
* This can spawn any entity found in Minecraft Pocket Edition, specified by the mobId, at the specified x, y, and z coordinates
* An image found in the assets folder of the Minecraft Pocket Edition archive can be used as the parameter `image`
* The parameters `x` `y` `z` `typeId` accept a number
* The parameter `image` accepts a string

###clientMessage
```
function clientMessage("text");
```
* This displays the specified text in the chat
* The parameter `text` accepts a string

###explode
```
function explode(x, y, z, radius);
```
* This causes an explosion, where the centre is at the specified x, y and z coordinates
* The size of the explosion is based upon the specified raduis
* The parameters `x` `y` `z` `radius` accept a number

###getCarriedItem
```
function getCarriedItem();
```
* This gets the Data Value of the item or block the player is currently holding
* Accepts no parameters

###getLevel
```
function getLevel();
```
* No information available

###getPitch
```
function getPitch(entity);
```
* This gets the entity's current pitch (up/down head rotation)
* Highest and lowest values are 90 and -90 respectively
* The parameter `entity` accepts a native entity
* If no parameter is specified, this will default to the player

###getPlayerEnt
```
function getPlayerEnt();
```
* This gets the player's native entity ID
* Accepts no parameters

###getPlayerX
```
function getPlayerX();
```
* This gets the player's current x coordinate
* Accepts no parameters

###getPlayerY
```
function getPlayerY();
```
* This gets the player's current y coordinate
* Accepts no parameters

###getPlayerZ
```
function getPlayerZ();
```
* This gets the player's current x, y and z coordinate
* Accepts no parameters

###getTile
```
function getTile(x, y, z);
```
* This gets the data value of the block at the specified coordinates
* The parameters `x` `y` `z` accept a number

###getYaw
```
function getYaw(entity);
```
* This gets the entity's current yaw (left/right head rotation)
* Has an infinite highest and lowest value
* The parameter `entity` accepts a native entity
* If no parameter is specified, this will default to the player

###preventDefault
```
function preventDefault();
```
* This prevents the default response of the action from occuring
* Accepts no parameters

###print
```
function print("text");
```
* This displays the specified text as a pop-up toast message
* The parameter `text` accepts a string

###rideAnimal
```
function rideAnimal(rider, target);
```
* This makes the `rider` ride the target
* attackHook must be used for this function to work
* The parameters `rider` `target` accept a native entity

###setNightMode
```
function setNightMode(isNight);
```
* No information available

###setPosition
```
function setPosition(entity, x, y, z);
```
* This sets the location of the specified entity to the specified coordinates
* The parameter `entity` accepts a native entity
* The parameters `x` `y` `z` accept a number
* If attackHook is not used, getPlayerEnt() can be used as the entity parameter

###setPositionRelative
```
function setPositionRelative(entity, x, y, z);
```
* This sets the location of the specified entity relative to the current coordinates
* The parameter `entity` accepts a native entity
* The parameters `x` `y` `z` accept a number
* If attackHook is not used, getPlayerEnt() should be used as the `entity` parameter

###setRot
```
function setRot(entity, yaw, pitch);
```
* This sets the rotation of the specified entity's head to the specified yaw and pitch
* The parameter `entity` accepts a native entity
* The parameters `yaw` `pitch` accept a number
* If attackHook is not used, getPlayerEnt() should be used as the entity parameter

###setTile
```
function setTile(x, y, z, blockId, damage);
```
* This sets the specified Block ID at the specified x, y, and z coordinates
* The parameters `x` `y` `z` `blockId` `damage` accept a number

###setVelX
```
function setVelX(entity, velocity);
```
* This sets the x velocity of the specified entity
* The parameter `entity` accepts a native entity
* The parameter `velocity` accepts a number
* If attackHook is not used, getPlayerEnt() should be used as the `entity` parameter

###setVelY
```
function setVelY(entity, velocity);
```
* This sets the y velocity of the specified entity
* The parameter `entity` accepts a native entity
* The parameter `velocity` accepts a number
* If attackHook is not used, getPlayerEnt() should be used as the `entity` parameter

###setVelZ
```
function setVelZ(entity, velocity);
```
* This sets the z velocity of the specified entity
* The parameter `entity` accepts a native entity
* The parameter `velocity` accepts a number
* If attackHook is not used, getPlayerEnt() should be used as the `entity` parameter

###spawnCow
```
function spawnCow(x, y, z, "image");
```
* This spawns a cow at the specified x, y, and z coordinates
* An image found in the assets folder of the Minecraft Pocket Edition archive can be used as the parameter "image"
* The parameters `x` `y` `z` accept a number
* The parameter `image` accepts a string
* Returns the entity spawned

###spawnChicken
```
function spawnChicken(x, y, z, "image");
```
* This spawns a cow at the specified x, y, and z coordinates
* An image found in the assets folder of the Minecraft Pocket Edition archive can be used as the parameter "image"
* The parameters `x` `y` `z` accept a number
* The parameter `image` accepts a string
* Returns the entity spawned

###spawnPigZombie
```
function spawnPigZombie(x, y, z, heldItemId, "image");
```
* This spawns a zombie pigman at the specified x, y, and z coordinates
* Accepts a data value for the heldItemId parameter
* An image found in the assets folder of the Minecraft Pocket Edition archive can be used as the parameter "image"
* The parameters `x` `y` `z` `heldItemId` accept a number
* The parameter `image` accepts a string
* Returns the entity spawned

***
```
addItemInventory(id, amount, damage);
bl_setMobSkin(entity, skin);
bl_spawnMob(x, y, z, typeId, skin);
clientMessage(text);
explode(x, y, z, radius);
getCarriedItem();
getLevel();
getPitch(par1Object);
getPlayerEnt();
getPlayerX();
getPlayerY();
getPlayerZ();
getTile(par1int, par2int, par3int);
getYaw(entity);
preventDefault();
print(text);
rideAnimal(rider, mount);
setNightMode(isNight);
setPosition(entity, x, y, z);
setPositionRelative(entity, x, y, z);
setRot(entity, yaw, pitch);
setTile(x, y, z, id, damage);
setVelX(entity, amount);
setVelY(entity, amount);
setVelZ(entity, amount);
spawnChicken(x, y, z, skin);
spawnCow(x, y, z, skin);
spawnPigZombie(x, y, z, itemId, skin);
```