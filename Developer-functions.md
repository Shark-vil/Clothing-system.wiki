**hook.Run("Clothing.Equip", player, itemClass)**
```LUA
-- Example:
hook.Run("Clothing.Equip", player.GetAll()[1], "clothing_vest")
```
**hook.Run("Clothing.Drop", player, itemClass, itemRemvoe)**
```LUA
-- Example:
hook.Run("Clothing.Drop", player.GetAll()[1], "clothing_vest")
-- If you don't want the player to throw an object:
hook.Run("Clothing.Drop", player.GetAll()[1], "clothing_vest", true)
```