```yml
# Feature Overview
Kind: Attribute Modifier
Extendable: yes/by code
JSON based: no
JSON config: yes
```

Modifiers are a new feature added in FVTM `3`!    
_Currently FVTM uses the 4th prototype of the Attribute System._

Modifiers can be appended to [[Attribute]]s to change their value    
and in effect change the vehicle's behaviour or appearance.

Modifiers are created in a similar way as Attributes.    
_Currently there are only 2 Modifier types, string and float._

**NOTE:** At the moment it is possible to let parts have attributes    
and modifiers too, but it is considered to be removed, so do not    
get used to them, or convince me they are useful for parts.


Example config (taken from FVP / C10):
```json
{
    "__comment": "Vehicle JSON file.",
    "Attributes":[
    	{ "id":"c10_doors_fl", "type": "boolean", "value": false, "editable": true, "seat": "driver" },
    	{ "id":"c10_doors_fr", "type": "boolean", "value": false, "editable": true, "seat": "pass_front" },
    	{ "id":"c10_doors_bl", "type": "boolean", "value": false, "editable": true, "seat": "pass_rear_left" },
    	{ "id":"c10_doors_br", "type": "boolean", "value": false, "editable": true, "seat": "pass_rear_right" }
    ],
    "Modifiers":[
    	{
    		"id": "weight", "type": "additive",
    		"target": "vehicle:weight",
    		"value": "125.445", "priority": "veryhigh"
    	}
    ]
}
```
Here an overview of the fields:
- `id` - the ID of the modifier
- `val` - the string value of this modifier if this is a string modifier,    
else do not create this field
- `value` - the float value of this modifier if this is a float modifier,    
else do not create this field
- `priority` - the priority of application of this modifier, the higher    
the sooner it will get processed, valid are: `VERYHIGH`, `HIGH`, `NORMAL`, `LOW`, `VERYLOW`
- `type` - the _modifier type_ of this modifier, available are:
  - `OVERRIDE` - overrides the attribute's value with it's own
  - `ADDITIVE` - adds to the attribute's value it's own
  - `PROCENT_ADD` - adds a percent (it's value being the percent)    
of the attribute's value to it
  - `PROCENT_DEC` - removes a percent (it's value being the percent)    
of the attribute's value from it
  - `PROCENT_SET` - sets a percent (it's value being the percent)    
of the attribute's value as the attribute's value
  - `OPPOSITE` - sets the attribute's value to opposite (e.g. `20 -> -20`)
  - `OTHER` - _unused_
- `update` - the update pass this modifier will be applied on, available are:    
`INITIAL` - on install/reset, `ENTITY` - on entity update (tick), `MANUAL` - manual
- `target` - the target of your modifier, you can fine tune the desired target as follows:
  - `self:<attributeid>` - the modifier is targetted to an attribute in the part itself
  - `part-<category>:<attributeid>` - the modfier is targetted to an attribute in a    
part under a specific category
  - `vehicle:<attributeid>` - the modifier is targetted to an attribute in the vehicle
