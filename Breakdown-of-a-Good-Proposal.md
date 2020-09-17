



## The Metadata

```yaml
tags:       [future, new-feature, product, gwi/all]
assigned:   [peter]
milestones: []
```

- this is where we place tags, assign people, and track them via milestones
- see [Tagging Issues](tagging-issues) for which tags to use




## The Title

> # 0: Enable Tool Mode on All Scripts

- Number is automatically assigned
- Name is distinct, short, and imperative
- **Bad:** *"Make the Delete Button Red"*
- **Good:** *"Users don't understand permanent deletion"*
- **Best:** *"Make Radio Deletion Obvious"*




## The Brief

> ## Brief
> - enable anyone using the editor to interact with the game *while they are editing it*
> - this allows us to use the editor to interact with the scene

- quickly describe the problem (two lines max)
- quickly describe how this change helps




## The Motivation

> ## Motivation
> - this allows faster development through immediate feedback
> - also allows far greater control over the scene versus whatever controls we try inventing on top of the editor
> - We need this as a baseline for user interaction

- provides contextual understanding of the problem
- *Where* did this problem come from?
- *Why* is this change being done?




## The Resolution

> ## Resolution
> - cleanup existing scripts
> - remove implied instantiation timings (from `_ready()`)
> - export internal variables to the editor

- *How* this will be done
- How long this might take (essentially the difficulty)
- Each of the sub-steps and skills required




## The Implications

> ## Implications
> - this is a new direction for development
> - it suggests any future scripts should also anticipate running in `tool` mode
> - also requires authors spend more time considering *when* and *how* things are instantiated
> - @peter201943 will be interested in the progress

- Besides the obvious, what are the implications of this action?
- What new issues implementing this issue will create/require?
- Link+names/@person who will be interested helps.
- Consider how *future developers* will need to react to this change




## The Scope

> ## Scope
> - this affects all existing scripts and scenes
> - any future authors will also need to be aware of this

- links+names of files this change should affect
- link+names/@person who will be affected




## The Dependencies

> ## Dependencies
> - [Semantic Cleanup and Segmentation](#https://github.com/drexelwireless/grid-web-interface/issues/1)

- any prior issues who must be resolved first




