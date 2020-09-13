
# Scene Conventions

## Root Name

The **root** node of any *scene* ***MUST*** be named the same as the filename.  
Example:  

```yaml
# File System Tree
res/:
  map/:
    Area51.tscn
```
```yaml
# In-Game Scene-Tree
Area51: # root node
  aliens:
  ...
```