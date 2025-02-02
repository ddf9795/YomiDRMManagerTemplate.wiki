Previous: [[Preparing The Frontend App|Preparing-The-Frontend-App]]

Within the `modding-scripts` folder of the repository lies several scripts used by _Your Only Move Is HUSTLE_ mods, **primarily character mods,** which allow it to take advantage of everything you just set up. Instructions lie within the scripts themselves and are mostly drag and drop, although the methods inside `Fighter.gd` will require intuition to slot into your mod code.

# A note on Decompilation Testing
By default, you will not be able to test your character's DRM functionalities in your _Your Only Move Is HUSTLE_ decompilation. You will need to add some custom code to your decompilation's `main.gd` file in order to do this.
1. Somewhere towards the top of the script, above `_ready()`, insert the following variables, replacing the names with more uniquely identifiable ones:
```
var authorname_charname_drm_manager

var authorname_charname_skin_features = []
```
**Do this for as many mods as you're including in your solution.**

2. Underneath the `_ready()` function **(NOT INSIDE OF IT)**, add the following function:
```
func setupDRMNode_Charname():
	if get_tree().get_current_scene().get_node_or_null("CharNameDRMManager") != null: # Replace with the name of your DRM Manager scene 
		authorname_charname_drm_manager = get_tree().get_current_scene().get_node("CharNameDRMManager") # Replace with the name of your DRM Manager scene 
	else:
		authorname_charname_drm_manager = Node.new()
		authorname_charname_drm_manager = preload("res://CharFolder/DRMManager.tscn").instance() # Replace CharFolder with the root folder of your character
		add_child(authorname_charname_drm_manager)
```
**Do this for as many mods as you're including in your solution.**

3. **Inside** the `_ready()` function, add the following lines of code **at the end**:
```
	setupDRMNode_CharName()
	authorname_charname_drm_manager.send_http_request('CharName', SteamHustle.STEAM_ID) # Replace CharName with the name of your character
```
**Do this for as many mods as you're including in your solution.**

**If you have done everything correctly, you should now be able to start your decompilation copy of the game and properly test your DRM features.**

Previous: [[Preparing The Frontend App|Preparing-The-Frontend-App]]