## Model Types
- TMT Models - Turbo Model Thingy, similar format used as in Flansmod.
  - it's a java file, thus needs compiling
  - adding animations is possible, and whatever else you usually can do with java
- JTMT Models - Custom JSON format.
  - supports most TMT features, in fact it's `json-tmt`
  - doesn't need compiling, it's a `json/text` file
  - no animations, besides those which are hardcoded in the mod
  - currently there are no converters for the latest format,
- Vanilla JSON - Currently ***NOT*** supported.
- Wavefront OBJ - Currently ***NOT*** supported.

## Tools
- SMP Toolbox (free version allows up to 200 part models*)
  - exports into FlansMod TMT format, which can be easly `"converted"` using an text editor.
  - has inbuilt Painting tool
  - other fancy tools
  - paid version only gives unlimited parts or more export ways, _DO NOT_ buy it unless you need or like it
- FME - Fex's Model Editor
  - far from done or functional

## Converting a Model made in SMP Toolbox
- Export the Model from Toolbox `as Flansmod Model`.
- Replace the `package` location at the top of the file to the package location of where the Model will be,<br>
e.g. `package net.fexcraft.mod.addons.<your addon id>.models;`
- Replace also those lines of code at the top
```java
import com.flansmod.client.model.ModelPlane;
import com.flansmod.client.tmt.ModelRendererTurbo;
import com.flansmod.client.tmt.Coord2D;
import com.flansmod.client.tmt.Shape2D;
```
into
```java
import net.fexcraft.mod.fvtm.api.Vehicle.VehicleData;//if you need it
import net.fexcraft.mod.fvtm.model.part.PartModel;//if it's a Part Model
import net.fexcraft.mod.fvtm.model.vehicle.VehicleModel;//if it's a Vehicle Model
import net.fexcraft.mod.lib.tmt.ModelRendererTurbo;
import net.fexcraft.mod.lib.tmt.Coord2D;//if using Shapes (not Shapeboxes!)
import net.fexcraft.mod.lib.tmt.Shape2D;//if using Shapes (not Shapeboxes!)
```
Also replace the extending class from `ModelVehicle` to either `VehicleModel` or `PartModel`, depending on which you are gonna use.
- Now replace some array/variable names into those used in FVTM,
e.g. `bodyModel` into `body`, available names you can find at [VehicleModel](https://github.com/Fexcraft/FVTM/blob/1.12.2/src/main/java/net/fexcraft/mod/fvtm/model/vehicle/VehicleModel.java) or [PartModel](https://github.com/Fexcraft/FVTM/blob/1.12.2/src/main/java/net/fexcraft/mod/fvtm/model/part/PartModel.java) respectively. You can of course create your own arrays, but beware that they aren't rendered by default, so you need to modify (override) the render methods, which are in the next points.
- ~~Usually you should also either comment out or remove the `flipAll();` line.~~ <- actually, it works again as legacy method.
- If you want to add custom animations or similar (if you know what you are doing) you can add (override) those methods:
```java
//FOR VEHICLES
@Override
public void render(VehicleData data, Object obj, Entity entity, int meta){
    //data = the VehicleData instance this vehicle is holding
    //obj = unused parameter
    //entity = the entity holding this vehicledata, IS NULL if the render call comes from a block
    //meta = metadata of the block the render call comes from, if it's rendered from a block.
}

//FOR PARTS
@Override
public void render(VehicleData data, String usedAS){
    //usedAs = category into which the part is installed
    //This method is mainly used to render from a block.
}

@Override
public void render(VehicleData data, String usedAS, Entity entity, int meta){
    //entity = The entity being rendered
    //This method is mainly called from the Entity rendered directly.
}
```
## JTMT
When a SMP-TMT into JTMT converter will be available,<br>
info about it will be wrote down here. I guess.

## Other useful things.
You can hold for example all 4 wheels of a vehicle inside one model, and still make any of them installable separately, configure them same as for example `T1` or `OT1` wheels (in the FVP Addon). Best example are the `default C7` wheels though (also in the FVP Addon).<br>
There are already hardcoded methods provided in FVTM which deal with rendering such wheels, which you can use like that:
```java
@Override
public void render(VehicleData data, String us){
    super.def_renderWheels4(data, us);
}

@Override
public void render(VehicleData data, String us, Entity vehicle){
    super.def_renderWheels4(data, us, vehicle);
}
```