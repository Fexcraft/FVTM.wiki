Materials are mostly just a way to create generic items which can be used to craft Vehicles or Parts.
Through time they may get more usage though, like lately the possibility to use them as **Fuel Containers**, or **Vehicle Keys**.
- - -
There are at least 2 ways to create a Material:
- via an JSON config (default way which will be explained)
- by extending the "Material" interface and registering in the proper registry event
- - -
## Examples
Example JSON's taken from GEP.
```json
RUBBER
{
    "RegistryName": "generic:rubber",
    "Addon": "fvtm:generic",
    "FullName": "Rubber"
}

DIESEL CANISTER
{
    "RegistryName": "generic:diesel_canister",
    "Addon": "fvtm:generic",
    "FullName": "Diesel Canister",
    "FuelType": "diesel",
    "MaxCapacity": 256
}

VEHICLE KEY
{
    "RegistryName": "generic:key",
    "Addon": "fvtm:generic",
    "FullName": "Generic Vehicle Key",
    "VehicleKey": true
}

GLUE (this one is not from GEP)
{
    "RegistryName": "test:glue",
    "Addon": "fvtm:test",
    "FullName": "Testing Glue",
    "Description": [
        "Holds Ages!",
        "",
        "&oThrows no Exceptions!"
    ]
}
```
- - -
## Explanation of the Fields.
- `RegistryName` - like the name states, the name under which it will be registered. It needs to be a [ResourceLocation](https://mcforge.readthedocs.io/en/latest/concepts/resources/#resourcelocation).
- `FullName` - a fancy alternative name for the Material, visible in e.g. the Item Tooltip
- `Description` - an JsonArray with an optional Item Description.
- `FuelType` - if adding this, the Material will be automatically set as Fuel Container, see [Fuels](https://github.com/Fexcraft/FVTM/wiki/Fuels)
- `MaxCapacity` - if using "FuelType", max capacity of the Fuel Container.
- `VehicleKey`- if setting this to `true`, the Material will be usable as Vehicle Key.
- - -
# Other useful info:
- Vehicles can have preferred Key, that means, as long as such a Material (which is also marked as Key) exists, you will get it when spawning in Vehicle Keys, instead of the Default Key.
- a config file for a Material should end with `.material`, else the Mod will skip the file when scanning the Addon.