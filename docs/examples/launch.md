---
icon: lucide/power
---

# Launch
There is situations where you want Discord to launch your game. For example, when you accept your friend invite to play the game.  

To solve that, you need to register inside Discord client how to launch your game (at least once).  

!!! tip
	It's recommended to do that as soon as possible (e.g. when the game open).

## Launch Command
Give to Discord the command to run to start your game:  

```gdscript title="GDScript"
func _ready() -> void:
	client.register_launch_command(application_id, "/path/for/the/game/executable")
```

### Runtime
We never know where the user will install the executable, so you should use some logic to find out. For example, registering the executable path at runtime:  

```gdscript title="GDScript"
func _ready() -> void:
	client.register_launch_command(
		application_id,
		ProjectSettings.globalize_path((OS.get_executable_path()),
	)
```

In this case, `ProjectSettings.globalize_path()` is used to convert to the correct OS style path.  

!!! warning
	During development (inside Godot Editor) the `OS.get_executable_path()` will result in the Godot executable path. Which would make Discord open Godot instead of your game.  

### Deep Link
Another option is to use [deep link](https://en.wikipedia.org/wiki/Mobile_deep_linking) (also knows as custom URI scheme in desktops):  

```gdscript title="GDScript"
func _ready() -> void:
	client.register_launch_command(application_id, "yourgame://")
```

## Launch Steam Game
In case your game was installed through [Steam](https://store.steampowered.com/), Discord knows how to make Steam launch your game just by using the [Steam App ID](https://partner.steamgames.com/doc/store/application).  

```gdscript title="GDScript"
func _ready() -> void:
	client.register_launch_steam_application(application_id, steam_app_id)
```

## References
- [Registering a Launch Command](https://docs.discord.com/developers/discord-social-sdk/development-guides/managing-game-invites#registering-a-launch-command)

!!! note
	Is not possible to unregister a command **through the SDK**.   

	---
	
	In Windows, open _Registry Editor_ and delete the registry at:  
	```
	Computer\HKEY_CURRENT_USER\Software\Classes\discord-APPLICATION_ID
	```