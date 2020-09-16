

## Links
- [Godot Quick Tip - Node Paths](https://www.youtube.com/watch?v=Y2eRKkbo5Vw)
- https://javflores.github.io/object-calisthenics/
- [What is “point free” style (in Functional Programming)?](https://stackoverflow.com/questions/944446/what-is-point-free-style-in-functional-programming)
- [Tacit programming](https://en.wikipedia.org/wiki/Tacit_programming)
- [Pointfree style in Python](https://www.reddit.com/r/Python/comments/mbs7j/pointfree_style_in_python/)


## Bad Code

```yaml
# player.tscn
scene:
  _type: Spatial
  player:
    _type: KinematicBody
    _script: player.gd
    head:
    _type: Spatial
      camera:
        _type: Camera3D
```
```gd
# player.gd
extends KinematicBody

var speed
var position
var rotation
var inventory
var camera
var gun
var walk

func _process(delta):
    if Input.Event is Event.Mouse and Input.MouseMoue == Captured:
        $Head/Camera.rotate(Input.Event.degrees.y)
        $Head.rotate(Input.Event.degrees.x)
```


## Good Example
```yaml
# player.tscn
scene:
  _type: Spatial

  player:
    _type: KinematicBody
    _script: player.gd

    held-item:
      _type: Node

    inventory:
      _type: Node
      _script: inventory.gd

    head:
      _type: Spatial
      _script: head.gd

      camera:
        _type: Camera3D
        _script: camera.gd
```
```gd
# camera.gd
```
```gd
# inventory.gd
# turn into singleton
extends Node

export var weapons: Array = [] setget set_weapon get_weapon
export var items: Array = [] setget set_item get_weapon
```
```gd
# head.gd
extends Spatial

func _process(delta):
    if Input.Event is Event.Mouse and Input.MouseMoue == Captured:
        rotate(Input.Event.degrees.x)
```


## Contrast with Unity
```yaml
# UNITY style COMPONENTS
player:
  _inventory:
    _type: script
  _walk:
    _type: script
  _look:
    _type: script
```
- each component then taks public references to everything else, set via inspector
- not good, does not care about transform tree









