~~## Note: the wiki will be only updated with info for FVTM 3 and up.~~
# Note: This wiki will not be updated anymore.
# As soon the new dedicated wiki is done this will will be deleted.
# Until then, this wiki is still moderately actual/valid.
New wiki: https://fexcraft.net/wiki/mod/fvtm

- - - 
# Welcome to the FVTM Wiki!

FVTM is a mod featuring and allowing you to create many things - relatively simple up to advanced.    
Among other you can create with FVTM packs:
- vehicles
- parts for vehicles
- materials / generic items
  - vehicle keys
  - fuel containers
- food & beverages
- fully functional (shipping) containers
- roadsigns

The wiki is still work in progress!
Help is appreciated!

# General Usage Guides
### Video Guides
- [Setting Up a Constructor and Basic Usage](https://youtu.be/oUiID2tKFUc)
- (Rail) [Junction & Track Placing](https://youtu.be/YhWpdJINuB0)
- (Rail) [Rail Placing GUI](https://youtu.be/b7-JKpDAdVE)
- (Road) [Road Placing GUI](https://youtu.be/MyPey50FgDY)
### More?
- if you made or know of a video or text guide please notify me and I'll add it here!

# Do I need to know java to make content?
### Depending on what you want to do - ``no``.    
A lot is pre-configured, a lot you can do via the config files.    
GUIs, Inventories, Fluids, Capabilities, all is there, you just give the mod your assets (textures/models)    
and a configuration file for each of the DataTypes (Vehicle, Part, Material, etc.) - that's it.   

You need to know java if you want to do more advanced things - like Vehicle Scripts.    
You have to know what you're doing then, but if you do, it's not all too hard either.

# Want to create Content?
#### Text Guides    
1. [[Setting Up]] (Standard Addon)    
2. [[Setting Up - Step 2]] (Standard Addon)
#### Video Guides:    
1. [FVTM PDK Setup](https://youtu.be/VFuscY-sU6Q) (covers text guide 1 and 2, standard addon)
2. [Converting SMP Models to FMT & regrouping+markers](https://youtu.be/dHksChaRSyo)
- - - - 
### Afterwards:
- [[Addon]]
- [[Vehicle]]
- [[Part]]
  - <- Integrated Installation Handlers ->
  - [[Part - Default Installation Handler]]
  - [[Part - Wheel Installation Handler]]
  - [[Part - Tire Installation Handler]]
  - [[Part - Connector Installation Handler]]
  - <- Integrated Functions ->
  - [[Part - Seats Function]]
  - [[Part - Wheel Function]]
  - [[Part - Engine Function]]
  - [[Part - Transmission Function]]
  - [[Part - Inventory Function]]
  - [[Part - Wheel Positions Function]]
  - [[Part - Container Function]]
  - [[Part - Slot Provider Function]]
  - [[Part - Color Function]]
  - [[Part - Tire Function]]
  - <- COMPAT Functions ->
  - [[Part - Emitter Function]] ([PotR Compat](https://github.com/Fexcraft/FVTM/wiki#compat-mods))
  - [[Part - Filter Function]] ([PotR Compat](https://github.com/Fexcraft/FVTM/wiki#compat-mods))
- [[Material]]
- [[Consumable]] (Food, Beverages)
- [[Block]]
  - [[MultiBlock]]
    - [[CraftBlockScript]] (default impl)
- [[Fuel]]
- [[RoadSign]]
- [[Container]] (shipping)
- [[RailGauge]]
- [[Cloth]]
- [[Recipes]] (for machines/multiblocks)

### Attributes / Customization
- [[Attribute]]
  - [Default Attributes](https://github.com/Fexcraft/FVTM/blob/833785ddae2bd12759db8e4940ea5c9cdcb8968c/src/main/java/net/fexcraft/mod/fvtm/data/vehicle/VehicleType.java#L57)
- (Attribute) [[Modifier]]

### Models & Visuals
- [[Model]]s (java, obj, jtmt, etc)
  - Java FVTM Format
  - WaveFront [[Obj Model]]
  - [[JTMT]]
- [[TurboList Program]]s
  - [[DefaultPrograms]].class
  - [[ConditionalPrograms]].class
  - [[FunctionalPrograms]].class
    - [[ProgramConditions]].class

### Things which require code or compiling:
- [[Vehicle Script]]s
  - [[ContainerScript]] (for creating custom cranes or other machines carrying containers)
- [[Part Installation Handler]] (custom)
- [[Part Function]] (custom)
- [[BlockScript]]s
  - [[CraftBlockScript]] (custom extension)

### Entity/Physics Systems:
- **Common System Components**
  - [[SwivelPoint]]s - swivel/rotation/pivot points
  - [Seat](https://github.com/Fexcraft/FVTM/wiki/Part---Seats-Function)s - positions at which players or entities can sit/stand in the vehicle
  - [[WheelSlot]]s - positional slots for installable wheels
- [[LegacySystem]] - old system for **LAND** and **WATER** vehicles.
  - [[LegacyData]] (vehicle config)
- [[BasicSystem]] - basic system for **LAND** vehicles, including better trailer handling then the before.
- [[RailSystem]] - an unique FVTM **RAIL** vehicle system.
  - [[Junction]]s
    - [[JunctionType]]s
    - [[Signal]]s
    - [[Track]]s
    - [[Preset]] (junctions & tracks)
  - [[RailData]] (vehicle config)
- [[Trains In Motion]] - integration into TiM's **RAIL** Vehicle System
  - [[TiM Data]] (vehicle config data)
- More added upon request, if reasonable.

### Compat Mods
- [FVTM-PotR](https://www.curseforge.com/minecraft/mc-mods/fvtm-pollution-of-the-realms-compat) (Pollution of the Realms)
  - [[FVTM-PotR]] (setup info)
- [FVTM-MTS](https://www.curseforge.com/minecraft/mc-mods/fvtm-immersive-vehicles-compat) (Immersive Vehicles)

### Other things:
- [[RGB]]
- [[ContentFilter]]
- [[NamedResourceLocation]]