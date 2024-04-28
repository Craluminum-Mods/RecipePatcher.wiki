# Documentation of JSON API of Recipe Patcher
## Introduction
Recipe Patcher is server-side dependency, which means that it should be installed only server-side, for example, when you host server or playing single-player. When you add integration with this mod, make sure to notify users of your mod about this!
### Patches
Recipe Patcher implements its own patching system. Any recipe can be patched. **At the moment only grid recipes are supported!**

There are currently three types of patches, each of them have their specific reasons to be used:
- `Replace` - replaces ingredients without changing output.
- `Copy` - copies original recipe and then replaces ingredients and output.
- `CopyReplaceIngredients` - copies original recipe and then replaces ingredients, but without changing output.

##### Load order: "Replace" patches applied first, "Copy" patches are applied last.

##### IngredientCode: 
##### IngredientCode: 
##### IngredientCode: 
##### IngredientCode: 
##### IngredientCode: 