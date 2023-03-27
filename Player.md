local me = World.GetLocalPlayer();
me:
* `float GetArmor()`
* `void SetArmor(armor)`
* `void SetPosition(pos)`
* `Vector GetPosition()` //local p = me:GetPosition(); p.x, p.y, p.z 
[* `Object GetWeapon()`](https://github.com/IXDH/Rage/wiki/Weapon)
* `GetVehicle()`
* `GetHealth()`
* `SetHealth(health)`
* `GetModelInfo()` // local model = me:GetModelInfo(); 
    model:
    * `GetCamDist()` 
    * `GetModelHash()`
    * `GetName()` // Работает только на Vehicle
* `GetGameState()`
* `IsPlayerModel()`
* `GetAnimalModelName()`
* `IsAnimal()`
* `IsMpPlayer()`