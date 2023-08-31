# The tutorial of creating maps

### Introduction
1. To begin making your own map you'll have to create a new folder in the `user://maps` directory.<br>
**`user://maps` on**
- Windows: `%AppData%\Liminal Walker\maps`
- Linux: `~/.local/share/Liminal Walker/maps`
- MacOS: `~/Library/Application Support/Liminal Walker/maps`

2. The name **MUSTN'T** contain:
- Spaces
- Special signs [`:` `;` `'` `"` `,` `.` `[` `]` `(` `)` etc.]

3. Inside the new folder create a new file called `data.ini`

### Configuring `data.ini`
1. Open the file in any text editor (can be windows built-in notepad, Notepad++ or any other text editor)
2. Copy this and paste in the text editor and replace values with your data
```ini
[data]
name=<Map name>
id=<Map ID : Suggested [author.mapname]>
author=<Your name>
version=1.0
```

### Creating the scene
1. Open [Godot engine](https://godotengine.org/), [Version 3.5.1-stable](https://github.com/godotengine/godot/releases/tag/3.5.1-stable) recommended
2. Create a new project with GLES3 backend
3. The map structure should look like this<br>
![image](https://github.com/CuteBladeYT/Liminal-Walker/assets/78739707/dedd44d3-7c23-42ab-b135-b58813974917)
4. Basically, all the light nodes (`OmniLight` and `SpotLight`) should be inside the
![image](https://github.com/CuteBladeYT/Liminal-Walker/assets/78739707/769dd85e-592b-499c-a57f-62d6b6440825)
 node.<br>
The actual map should be present in 
![image](https://github.com/CuteBladeYT/Liminal-Walker/assets/78739707/b3eee29a-d62b-425c-b02c-4cca24875a1c)
5. Create a built-in script into the root node of your map:<br>
![image](https://github.com/CuteBladeYT/Liminal-Walker/assets/78739707/64e32aab-d4e8-419f-80f9-940909dbb262)
6. This is how the script should look like from beginning<br>
![image](https://github.com/CuteBladeYT/Liminal-Walker/assets/78739707/9edf9ff8-b960-4ed1-8634-679c29da3f97)
```gd
extends Spatial

# If the map is fully initialized
var _mapReady: bool = false

# The player node
var player: KinematicBody

# Map nodes
onready var world_env: WorldEnvironment = self.get_node("world_env")
onready var sun: DirectionalLight = world_env.get_node("sun")
onready var lights: Spatial = self.get_node("lights")
onready var map: Spatial = self.get_node("map")

func main() -> void:
    pass # Here's your script's main function executed on startup
```
7. You're ready to go!

### Interactive map
1. To make map interactive the game provides player's raycast
```gd
var raycast: RayCast = player.action
```
2. Example of what you can do with this:<br>
![image](https://github.com/CuteBladeYT/Liminal-Walker/assets/78739707/19f30c56-3816-4a7b-a6d2-1c3561ec7d3c)
