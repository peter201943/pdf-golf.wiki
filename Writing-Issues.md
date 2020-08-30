
# Writing Issues

## Title

Choose an *ACTIVE* name, a *COMMAND* that in 3-4 words, tells us *what to do*.  
This turns the *issue* into an *argument*, and allows us to discuss it.  
Choose something specific. Not just "Multiplayer Doesn't Work", but "Fix Multiplayer over Internet Sockets".  

## Body

The Body *must* have the following sections:

### Brief

Quickly describe the problem in 2-3 sentences.

### Why

Why is this change necessary?

### Difficulty

How hard do we think making this change will be?  
Are we qualified to give this estimate?  
Who will be involved?  
How broad is the change?  

### Side Effects

What dependencies does this change have on the rest of the project?  
Who/What will be affected by this change?  

## Example

```md
## Brief

Presently, the project is split into two other projects called

- `server`
- `client`

We should combine these two projects under a single name, and allow clients to choose if they will behave as servers or not.

Too many of the features of server and client are identical, and deserve to be made into their own *Scenes*, but not two entirely separate *Projects*

## Why

Continuing down this path will make the project much harder to work on and think about.

Splitting the project up into two separate *Projects* doesn't fit with *Godot*'s design philosophy. (The more appropriate abstraction should be *Scenes*, with a *Server* scene and *Client* scene).

## Difficulty

The only difference is a single script called **`network.gd`**.

Refactoring this script into **`client.gd`** and **`server.gd`** should be relatively straightforward.

## Side Effects

Refactoring the script will also necessitate renaming some variables and assets.

See *Asset Cleanup* (link coming soon, standby for edits) on this front
```

