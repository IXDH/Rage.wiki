local me = World.GetLocalPlayer();
\nme:
* `float GetArmor()`
* `void SetArmor(armor)`
* `void SetPosition(pos)`
* `Vector GetPosition()` //local p = me:GetPosition(); p.x, p.y, p.z 
* [`Object GetWeapon()`](https://github.com/IXDH/Rage/wiki/Weapon)
* [`Object GetVehicle()`](https://github.com/IXDH/Rage/wiki/Vehicle)
* `float GetHealth()`
* `void SetHealth(health)`
* `Object GetModelInfo()` // local model = me:GetModelInfo(); 
    model:
    * `GetCamDist()` 
    * `GetModelHash()`
    * `GetName()` // Работает только на Vehicle
* `GetGameState()`
* `IsPlayerModel()`
* `GetAnimalModelName()`
* `IsAnimal()`
* `IsMpPlayer()`