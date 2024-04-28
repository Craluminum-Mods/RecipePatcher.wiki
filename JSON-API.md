# Documentation of JSON API of Recipe Patcher


## Introduction
Recipe Patcher is server-side dependency, which means that it should be installed only server-side, for example, when you host server or playing single-player. When you add integration with this library, make sure to notify users of your mod about this!


### Patches
Recipe Patcher implements its own patching system. Any recipe can be patched (at the moment only grid recipes are supported!)

There are currently three types of patches, each of them have their specific reasons to be used:
- `Replace` - replaces ingredients without changing output.
- `Copy` - copies original recipe and then replaces ingredients and output.
- `CopyReplaceIngredients` - copies original recipe and then replaces ingredients, but without changing output.


##### Load order
`Replace` patches applied first, `Copy` patches applied last.

Example:
```json
{
    "type": "Copy",
    "conditions": [{ "when": "VanillaVariants_ArmorStand_Enabled", "isValue": "true" }],
    "dependsOn": [{ "modid": "wildcrafttree" }],
    "outputCode": "armorstand",
    "outputCodeNew": "wildcrafttree:armorstand-{wood}",
    "ingredients": [{ "ingredientCode": "plank-*", "Code": "wildcrafttree:plank-*", "Name": "wood", "SkipVariants": ["oak"] }]
}
```


### Patch Properties


#### Enabled (_bool_)
If set to `false`, patch won't be applied. For example:
```json
"enabled": false
```


#### Type (_EnumRecipePatchType_)
Available types: `Replace`, `Copy`, `CopyReplaceIngredients`. For example:
```json
"type": "Replace"
```


#### Conditions (_PatchCondition[]_)
You need code for this to work.

Applies patch if all config values set by code in `api.World.Config` were matched. For example:
```json
"conditions": [{ "when": "SomethingEnabled", "isValue": "true" }]
```


#### DependsOn (_PatchModDependence[]_)
Applies patch only when specific mods are loaded / not loaded. For example:
```json
"dependsOn": [{ "modid": "wildcrafttree" }]
```
Example for not loaded mod:
```json
"dependsOn": [{ "modid": "wildcrafttree", "invert": true }]
```


#### OutputCode (_string_)
Applies patch only when output code is matched. Supports wildcards and regex. For example:
```json
"OutputCode": "bed-wood-head-north"
```
Example for wildcard:
```json
"OutputCode": "log-*"
```


#### OutputCodeNew (_string_)
Changes output code to new code. For example:
```json
"OutputCode": "bed-wood-head-north",
"OutputCodeNew": "modid:bed-{wood}-head-north",
```
In this example I used {wood}, because some ingredients have `"name": "wood"` property

> todo
#### Ingredients (_IngredientPatch[]_)


#####