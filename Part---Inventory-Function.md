```yml
# Function Overview
Name: Inventory Function
Function: allows the part to store an Inventory
From FVTM: yes
```

The Inventory Function allows the part to hold an inventory which    
can store either Items or Fluids (and in the future maybe more).   
It will be available then in the Vehicle.

Example config (taken from [FVP](https://github.com/Fexcraft/FVP/blob/master/src/main/resources/assets/fvp/config/parts/c10/C10Interior.part)):
```json
{
    "__comment": "Part JSON file.",
    "Function":{
    	"id": "fvtm:inventory",
        "type": "ITEM",
        "capacity": 5
    }
}
```
Here an overview of the available fields:
- `id` - the id of the function, it is `fvtm:inventory`
- `type` - Inventory Type, can be `ITEM` or `FLUID` (see [InventoryType](https://github.com/Fexcraft/FVTM/blob/1.12.2/src/main/java/net/fexcraft/mod/fvtm/data/InventoryType.java))
- `capacity` - max stacks capacity (ITEM) or mB capacity (FLUID)
- `fluid` - optional, the default fluid if FLUID type (*may be defunct*)
- `seats` - optional, either a single string or string array    
sets from which seats the inventory can be accessed    
(note: driver can access any inventory in the vehicle)    
_"external"_ is a special value to make it accessible from outside    
_"external-locked"_ is also from outside, but even when the vehicle is locked
- `whitelist` - optional _whitelist_ to allow only specific items, pattern as follows:
  - `{ "id": "minecraft:stone", "meta": 2 }`, the meta value is _optional_
- `blacklist` - optional _blacklist_ to disallow specific items, pattern as follows:
  - `{ "id": "minecraft:stone", "meta": 2 }`, the meta value is _optional_