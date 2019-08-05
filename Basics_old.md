A lot of core features of FVTM are things which at times before it existed, were lacking in other mods allowing to make vehicles, or were plain simply very time consuming.

FVTM as of now holds various `data types/compounds`, every one with an own specification, but they also have a lot in common, current ones as of when writing this being:
- Vehicles
- Parts (`Vehicle Parts`)
- Part Attributes
- Materials
- Consumables (`Food`)
- Blocks
- - - -
A **Vehicle** is a data compound which holds various data about the vehicle, like:
- Name
- Description
- Model
- Primary/Secondary selected Colors
- Selected Texture / Available Textures
- List of Installed Parts

A vehicle can be spawned as an drive-able entity, it's general look depends on it's Model, the selected color (if the model does support re-painting), the Texture and `Installed Parts`.
- - - -
A **Part** is a data compound which holds various data about the Part, aswel data which can change the Vehicle's behaviour, e.g.:
- Name
- Description
- Model
- Selected Texture / Available Textures
- Attributes (e.g. `Seats`, `Engine`, `Fuel Tank`, `Lights`, `Inventory`)
- Vehicle Scripts

A part's model will be rendered on the vehicle it has been installed on, that way you can do "car tuning",
install **custom fenders, seats, steering wheels, wheels, rims, doors, hoods, et cetera**.
The part's Attributes are capable to change how to vehicle behaves, as example a if a part has the `Seat` attribute, it can add additional sitting points for players to sit in a vehicle, that way you could make a car into which you can either install a "Seats" part, or instead install a part which allows you to carry Items or even Fluids.
> A Vehicle Script, which usually is appended to a Part, is a custom and **OPTIONAL** piece of _JAVA_ code, which can change some of the vehicle's behavior, there are a few scripts added in the default addons, and let me say again, it is **optional**, so don't worry if you don't know java. Someday the scripts may support javascript if anyone is interested.
- - - -
A **Material** is usually a generic Item, which can be created via a simple tiny config, to be for example used as _Material_ for crafting a part or vehicle, or anything else.
- Name
- Description
- ... quite much that's it.
- _Can be used as "Vehicle Keys"_
- _Can be used as "Fuel Containers/Canisters"_

Materials behave mostly like normal items, in addition to that you can configure them to work as "Vehicle Key", and you can configure a Vehicle/Car to use that "Material" as default Key Type.
- - - -
A **Consumable** is also another type of generic Items, this ones are specifically for "consumption", meaning, these items you can eat or drink, they hold data like for example:
- Name
- Description
- Saturation
- Health
- Type ('food or drink/beverage')
- TAN Data (`Tough as Nails`) _**optional**_

Consumables are basically just that, items to consume, but you can setup them with a simple config!
> "TAN Data" are optional values like "hydration", "thirst" modificators which work for `drinks/beverages` if the **Tough As Nails** Mod is installed.
- - - - 
A **Block** is the newest Datatype, it basically allows you to either add fancy Blocks using TMT/`"Toolbox"` Models which you could use as Decoratioon, or alternatively, as Functional MultiBlocks! Most configurable through config (except logic, that still needs a script, but I may be able to help there). They hold data like:
- Name
- Description
- Model
- Inventories
- Fluid Tanks
- Script (Optional)
- Multiblock-Connection Data

If there would be a higher request, I could someday maybe add the possibility to make the Block Scripts in JS (`Javascript`).
- - - -