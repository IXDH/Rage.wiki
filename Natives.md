* * Enum
* `.Int`
* `.Float`
* `.Vector`
* * Natives
* `.ExecuteVoid(hash, table_args)`
* `.ExecuteInt(hash, table_args)`
* `.ExecuteFloat(hash, table_args)`
* `.ExecuteVector(hash, table_args)`
* `PedToInternal(int ped)`
* `VehicleToInternal(int vehicle)`
1. -- local me = Natives.ExecuteVoid(0xD80958FC74E988A6, {});
1. -- local myHealth = Natives.ExecuteInt(0xAFBD61CC738D9EB9, {
1. -- ["0"] = me, ["0t"] = Enum.Int,
1. -- })
1. -- cout(tostring(myHealth))
1. -- cout(tostring(Natives.PedToInternal(me):GetVehicle():SetGravityValue(5)))