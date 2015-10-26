###### This is a detailed documentation of the Item functions

***

###addCraftRecipe
```
function Item.addCraftRecipe(id, count, damage, ingredients);
```
- Adds a crafting recipe.
- `id`: the resulting item you get from the recipe
- `count`: how much of that item
- `damage`: the damage of that item
- `ingredients`: the recipe itself (`[inputid, inputcount, inputdamage, ...]`)
Example:  
```js
Item.addCraftRecipe(256 /* id for shovel */, 1 /* only one */, 0 /* damage is zero */, [1, 1]); //gives iron shovel from stone ;)
```
Ingredients too hard? Here is how it works. You specify this in order, repeating it again for more items.
```js
[id, count, damage]
```
So if you wanted the recipe to consist of one stone, you would put:
```js
[1, 1, 0]
```
But if you wanted the recipe to consist of one stone, one iron shove, you would put:
```js
[1 /* id (stone) */, 1 /* how much we want */, 0 /* stone has no damage */, 256 /* id of the item (shovel) */, 1 /* how much of id we need */, 0 /* damage */]
```

###addFurnaceRecipe
```
function Item.addFurnaceRecipe(inputId, outputId, outputDamage);
```
* No information available

###getName
```
function Item.getName(id, damage, raw);
```
* No information available

###setCategory
```
function Item.setCategory(id, category, whatever);
```
* No information available

###setMaxDamage
```
function Item.setMaxDamage(id, maxDamage);
```
* No information available

***

```
Item.addCraftRecipe(id, count, damage, ingredients);
Item.addFurnaceRecipe(inputId, outputId, outputDamage);
Item.getName(id, damage, raw);
Item.setCategory(id, category, whatever);
Item.setMaxDamage(id, maxDamage);
```