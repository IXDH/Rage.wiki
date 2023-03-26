Enum
* `.Int`
* `.Float`
* `.Vector`
Natives
* `.ExecuteVoid(hash, table_args)`
* `.ExecuteInt(hash, table_args)`
* `.ExecuteFloat(hash, table_args)`
* `.ExecuteVector(hash, table_args)`
-- local me = Natives.ExecuteVoid(0xD80958FC74E988A6, {});
-- local myHealth = Natives.ExecuteInt(0xAFBD61CC738D9EB9, {
-- cout(tostring(myHealth))
