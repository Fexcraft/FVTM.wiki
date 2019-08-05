```yml
# Data Overview
DataType: ROADSIGN
File Ending: .sign
Has Own Item: no
Has TMT Model: yes

Config location: ./assets/<packid>/config/roadsigns/<here>.sign
Model location: CUSTOM or PREDEFINED
```

RoadSigns are a quick way to add "simple" road signs into the game!    
You can either use predefined models (advisable) or a custom one.    

Some examples are at [GEP](https://github.com/Fexcraft/FVTM/tree/1.12.2/src/main/resources/assets/gep/config/roadsigns)!
- - -
Here the overview of the Fields in a roadsign json config file:
- `RegistryName` - the registryname, should be `packid:roadsign_id`
- `Addon` - the addon the roadsign is in, e.g. `fvtm:gep`
- `Description` - can be either a `string` (supports line breaks `\n`) or `string array`
- `Model` - the [[Model]], can be either custom, or predefined (see bellow)
- `Texture` - the texture of this roadsign, a `ResourceLocation` (see similar: [[NamedResourceLocation]])
- - -
You can use "predefined models" by specifying their ID, and eventually,    
their active "layers" (not all do have them though!), e.g. `circle;layers-0,2,3`        
For example usage check GEP (link above)!    
Available predefined models (and alternative IDs):
- `circle`, `round` - round model with border, has 4 layers
- `circle_flat`, `round_flat` - round model without border
- `triangle_down`, `tri_down`- down pointing triangle with border, has 4 layers
- `triangle_up`, `tri_up` - up pointing triangle with border, has 4 layers
- `quad`, `rectangle`, `rect` - flat rectangular shape without border (rounded corners)
- `octagon`, `octa` - octagonal model with border
- `octagon_glat`, `octa_flat` - octagonal model without border
- `diamond`, `dia` - "diamond" shaped model with border, has 1 layer
- `diamond_flat`, `dia_flat` - "diamond" shaped model without border, has 1 layer

If you want a visual representtion of them, or something to preview them textured   
grab [FMT (Fex's Modelling Toolbox)](https://github.com/Fexcraft/FMT-Standalone/releases) and take the `.fmtb` from this repository ([link here](https://github.com/Fexcraft/FVTM/tree/1.12.2/models)).    
`NOTE:` The road sign models - even though available for download - are licensed like anything else.    
They are out here as a help for you to create textures. Further redistribution is not intended and forbidden.
- - -
This datatype **`OVERRIDES`** the default Item Rendering, it displays the RoadSign's model in full scale as Item.