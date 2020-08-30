
# Code Conventions

## Example Good Script
```gdscript
func fire_rockets(rockets: int, type: str) -> None:
    """Spawn some rockets of a kind and fire them"""
    rocket_launcher.anim = "firing"
    for i in range(0, rockets):
        rocket = load(type).new()
        rocket.look_at(my_target)
        rocket.firing = true
    rocket_launcher.anim = "idle"
```

## In General
- Include a Docstring (`""" ... """`)
- Add type annotations where possible
- Avoid `$node` notation (assign to variable instead)