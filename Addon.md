```yml
# Data Overview
DataType: ADDON
File Ending: .fvtm

Config location: ./assets/<packid>/addonpack.fvtm
```

Addon packs are the very beginning for adding content via FVTM.    
For an addon to work, especially if you are not hardcoding one via code,    
you need to create an `addonpack.fvtm` file in the `/assets/<packid>` directory.

- - -
Here the overview of the Fields in a addon json config file:
- `RegistryName` - the registryname, usually `fvtm:packid`
- `Name` - this Addon's name
- `Authors` - json array, list of Authors of this Addon
- `Author` - string, name of this Addon's Author
- `URL` - url of this Addon (official post, website, etc)
- `License` - link to this Addon's license
- `UpdateID` - Fexcraft [FCL API Update ID](https://fexcraft.net/servioices/fcl) (public use not available yet)
- `GenerateLang` - DEV boolean value, if on boot FVTM should check for missing lang file entries and fill them out    
  (please remember to turn this back off, else every time you launch a (dev) instance this will run)
- `GenerateItemJson` - DEV boolean value, if on boot FVTM should check for missing item json models and generate defaults    
  (please remember to turn this back off, else every time you launch a (dev) instance this will run)
- `GenerateItemIcon` - DEV boolean value, if on boot FVTM should check for missing item icons and generate defaults    
  (please remember to turn this back off, else every time you launch a (dev) instance this will run)
- `CreativeTabs` - optional array of CreativeTab ids for this Addon
- `ClothMaterials` - optional, json object with <key, object> pairs of [[ClothMaterial]]s for Clothes,    
example :
```js
"ClothMaterials":{
    "my_material":{
        "durability": 256,
        "damage_reduction": [ 1, 2, 3, 1 ],//feet, legs, chest, head
        "toughness": 1
    },
    "durr_leather":{
        "durability": 2048,
        "damage_reduction": [ 1, 1, 1, 1 ],//feet, legs, chest, head
        "toughness": 0
    }
}
```
- `JavaModels` - optional, if this pack uses Java Models, to be used with packs    
that can be loaded as resourcepacks but use compiled java (class) models
- - -
# "Lite" Packs
Starting with FVTM 3.6.56 you can create "lite" addon packs.    
Their main advantage is they do not need to be registered as mod    
nor need the relevant files, being optimal for very small packs    
or server side tweak packs (e.g. adding just recipes).    
On the other side, you can not use some kinds of Java Models    
or custom code inside of such a pack (but you can use anything    
FVTM or packs loaded as mods provide still!).

# Pack Types
Rough Pack type overview:
- `Standard Addon` ("hard" Addon)
  - registered as Mod
  - can make use of Java [[Model]]s
  - can add new implementations of various FVTM functions, programs, features, etc
  - **installation**: goes to `/mods/` folder
- `Lite Addon` (ResourcePack type)
  - registered as ResourcePack
  - can not use Java Models (unless configured to & compiled)
  - can not implement anything new via code
  - has to be selected as **active** resourcepack for textures to load
  - **installation**: goes to `/resourcepacks/` folder on client side, `/config/fvtm/packs/` on server side
- `Lite Addon` (Config-Only Type)
  - **not** registered as Mod or ResourcePack
  - almost same as resourcepack type addon
  - can not use Java Models (unless configured to & compiled)
  - can not implement anything new via code
  - can not provide textures
  - **installation**: goes intto `/config/fvtm/packs/` folder

Please note that both types of "Lite" addons are pretty much the same,    
it depends on you if you provide a `pack.mcmeta` file so that minecraft    
recognises it as a _ResourcePack_ and accepts in /resourcepacks/ folder.    
Otherwise it can be only loaded via /config/fvtm/packs.
