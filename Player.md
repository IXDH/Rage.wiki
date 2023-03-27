local me = World.GetLocalPlayer();<br />
me:
* `float GetArmor()`
* `void SetArmor(armor)`
* `void SetPosition(pos)`
* `Vector GetPosition()` //local p = me:GetPosition(); p.x, p.y, p.z 
* [`Object GetWeapon()`](https://github.com/IXDH/Rage/wiki/Weapon)
* [`Object GetVehicle()`](https://github.com/IXDH/Rage/wiki/Vehicle)
* `float GetHealth()`
* `void SetHealth(health)`
* [`Object GetModelInfo()`](https://github.com/IXDH/Rage/wiki/Model)
* `int GetGameState()` //тут нужен коммент какие состояния есть
* `bool IsPlayerModel()` //используются для обнаружения Player's, в проектах Rage
* `string GetAnimalModelName()`
* `bool IsAnimal()`
* `bool IsMpPlayer()` //является ли игрок под управлением ИИ (использовать в гта Онлайн)
![image](https://user-images.githubusercontent.com/25651720/228057278-242875db-9a4c-4284-bcaa-2bee7ae12602.png)
