An Addon is the base for creating content, since content needs to be assigned to an Addon, so that the Mod can process it correctly (or at all, rather) and also prevents issues like `"name already in use in another addon"`, since all content will be prefixed with the addon's ID.<br>
Addons are also similarly registered like Mods, which causes their resources being placed like in mods/resourcepacks under it's ID (e.g. `assets/fvp/textures/items/c2.png`, where `fvp` is the Addon ID).
- - -
There are at least 3 ways to create an Addon.
- Generic, thus a  purely JSON based addon.
- Custom addon, thus a class implementing the [Addon](https://github.com/Fexcraft/FVTM/blob/1.12.2/src/main/java/net/fexcraft/mod/fvtm/api/Addon.java) interface, and registered in the proper [Forge Registry](https://mcforge.readthedocs.io/en/latest/concepts/registries/) event.
- Hybrid Addon, a mix of the 2 above, where you can configure all common settings in the JSON, but also define a `class` file which the mod will try to load (and also register for you!), that class has then access to some methods (mostly registry events) and of course the whole Minecraft and Forge system.
- - -
Here an example Addon JSON config taken from GEP, you can directly copy it over and modify if you're about to create an addon!
<br>
The JSON file should be placed at the root (base) folder of your Addon and be called `addonpack.fvtm`!
<br>
(note: remove the `"class"` line if you make just an json addon!)
```
{
  "id": "fvtm:generic",
  "name": "General Essentials Pack",
  "url": "http://fexcraft.net/download?modid=addon-gep",
  "updateid": "addon-gep",
  "license": "https://fexcraft.net/license?id=mods",
  "dependencies": [],
  "authors": [
    "01e4af9b-2a30-471e-addf-f6338ffce04b"
  ],
  "class": "net.fexcraft.mod.addons.gep.GeneralEssentials",
  "version": "1.3"
}
```
- - -
## Explanation of the Fields.
- `id` - the ID of the Addon. It needs to be a [ResourceLocation](https://mcforge.readthedocs.io/en/latest/concepts/resources/#resourcelocation) due to how it's registered via Forge.
While the first part is pretty irrelevant for FVTM, you can call it for example `fvtm` or `minecraft`.
The second part is what will be needed for defining part `RegistryNames (ResourceLocations)`, also all assets will be located and searched under that ID.
- `name` - a fancy name for the Addon. Perhaps rarely visible ingame.
- `url` - URL to the website or download site of the Addon.
- `updateid` - ID for the FCL Update Checker module, which is planned to be made available for public use.
- `license` - URL/Link to the Addon's License, if any.
- `dependencies` - an Json Array with registry names (resourcelocations) of Addons this Addon needs to run, GEP which is used in this example has no dependencies, since it's the default Addon.
- `authors` - an Json Array with UUID's of the Addon Creators.
- `class` - optional field to let the mod load your custom Addon class extending [HybridAddon](https://github.com/Fexcraft/FVTM/blob/1.12.2/src/main/java/net/fexcraft/mod/fvtm/impl/HybridAddon.java).
- `version` - Version Number of the Addon, quite optional, required if using the Update Checker.
- - -
# Other useful info:
- You can view Addon details ingame by using the `/fvtm addons` command.
- FVTM itself has barely any default content, most important things like default part Attributes are inside GEP, which that way is also a great example of an Hybrid Addon.