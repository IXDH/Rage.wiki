* * Enum.
* `Int`
* `Float`
* `Vector`
* * Natives.
* `ExecuteVoid(hash, table_args)`
* `ExecuteInt(hash, table_args)`
* `ExecuteFloat(hash, table_args)`
* `ExecuteVector(hash, table_args)`
* `PedToInternal(int ped)`
* `VehicleToInternal(int vehicle)`
* `GetAllPeds()`
* `GetAllVehicles()`
1. -- local me = Natives.ExecuteVoid(0xD80958FC74E988A6, {});
1. -- local myHealth = Natives.ExecuteInt(0xAFBD61CC738D9EB9, {
1. -- ["0"] = me, ["0t"] = Enum.Int, // 0 - номер аргумента, t - тип аргумента, 0t - тип нулевого аргумента
1. -- })
1. -- cout(tostring(myHealth))
1. -- cout(tostring(Natives.PedToInternal(me):GetVehicle():SetGravityValue(5)))
![image](https://user-images.githubusercontent.com/69794183/227788203-1be13657-14db-41bd-a7fc-9c79b04dd98f.png)
