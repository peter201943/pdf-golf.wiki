```yaml
tags:       [future, new-feature, product, gwi/all]
assigned:   [peter]
milestones: []
```

# 0: Enable Tool Mode on All Scripts

## Brief
- enable anyone using the editor to interact with the game *while they are editing it*
- this allows us to use the editor to interact with the scene

## Motivation
- this allows faster development through immediate feedback
- also allows far greater control over the scene versus whatever controls we try inventing on top of the editor
- We need this as a baseline for user interaction

## Resolution
- cleanup existing scripts
- remove implied instantiation timings (from `_ready()`)
- export internal variables to the editor

## Implications
- this is a new direction for development
- it suggests any future scripts should also anticipate running in `tool` mode
- also requires authors spend more time considering *when* and *how* things are instantiated
- @peter201943 will be interested in the progress

## Scope
- this affects all existing scripts and scenes
- any future authors will also need to be aware of this

## Dependencies
- [Semantic Cleanup and Segmentation](#https://github.com/drexelwireless/grid-web-interface/issues/1)