---  
tag: [ci-491, griefers-golf, gg, pdf, project-dayfairer, peter, rant, todo, plan, future, work, omg, drexel]  
change:  
- time: 2020-09-22T15:59:00  
  user:  
    name: Peter Mangelsdorf  
    email: pjm349@drexel.edu  
---  




## Brief

Ok, godot's network model is irritating. **FINE**. I'll work with it *for now* until I can make it work nicely.

I need to get the *Golfer*, **Griefer**, **GolfBall**, and **Trap** working for the demo.

That means each one needs to be a NETWORK AGENT, as in, ON BOTH THE SERVER AND THE CLIENT SIMULTANEOUSLY...

I didn't get enough time to finish messing around with cleaning up the network model, which means this is going to be ***ONE GREAT BIG UGLY HACK***.




## Plan

- Hack the `Source/Player.tscn` to fit being both a **prop** (trap, golf-ball) (no user-input, must run server-side (puppets))
- and being a **player** (griefer, golfer)
- since we have *two* kinds of **players**, I am going to take the **ultimate lazy hack** and modify `Source/Player.gd`
- **HOWEVER!** We shall not abandon all decency here!
  - I am going to simply *extend* the script to simply check if a `griefer.tscn` or `golfer.tscn` scene has been instantiated as a child
  - this tells the player what it is allowed to do and how it must exist
  - **BUT!** This is still a monumental *HACK*!
    - *Griefer* and *Golfer* are not actual *players*, this has consequences to architecture, makes it utterly terrible to work with
    - we will be doing run-time changes (**BAD**) rather than edit-time changes (**GOOD**) (make griefer-player and golfer-player their own scenes)
    - we will be *removing* features from *player* to turn it into a prop
      - Essentially more run-time flags (**BAD**) to check if we are a prop or not
      - also we need to code server-side stuff to facilitate player interactions \**Bangs head on Desk*\*...
- We will need health. easy enough. this is just going to be a signal-emitting counter
  - signals: `hurt`, `die`, `heal`, `respawn`
  - methods: `hurt(life: int) -> void`, `heal(life: int) -> void`, `respawn(life: int) -> void`
  - state: `alive: bool`, `health: int`
  - reuse this for scoring




## Status

- [ ] **Player Switching Hack Works**
- [ ] **Player Switching Complete**
  - [ ] **Griefer-Player**
  - [ ] **Golfer-Player**
  - [ ] **Prop-Player**
- [ ] **Sounds Work on Both Client and Server**
- [ ] **Health Complete**
  - [ ] **Players Live (SERVER-SIDE)**
  - [ ] **Players lose interaction on death (SERVER-SIDE)**
- [ ] **Golf-Ball Complete**
  - [ ] **Golf Ball is Rigidbody**
  - [ ] **Golf Ball Reacts to Club (SERVER-SIDE)**
- [ ] **Zapper-Trap Complete**
  - [ ] **Zapper Detects Players (SERVER-SIDE)**
  - [ ] **Zapper Hurts Players (SERVER-SIDE)**
  - [ ] **Zapper Can be Hurt (SERVER-SIDE)**
  - [ ] **Hurt Noises**
  - [ ] **Kill Noises**
- [ ] **Golfer Complete**
  - [ ] **Hurt Noises**
  - [ ] **Score Noises**
  - [ ] **Kill Noises**
  - [ ] **Golf Club Swinging and Charging**
  - [ ] **Golf Club Interactions (SERVER-SIDE)**
- [ ] **Griefer Complete**
  - [ ] **Trap Placement**
  - [ ] **Trap Planning Placement**
  - [ ] **Hurt Noises**
  - [ ] **Score Noises**
  - [ ] **Kill Noises**




## Progress
- I'll come back here over time to try and describe how this is going
- **`2020-09-22T16:09:00`**: Cleanup Repos, move files around, have music files to hopefully add to the atmosphere
- **`2020-09-22T16:28:00`**: Fix Wiki, Remove Superfluous sections, add *this* page
- **`2020-09-22T16:41:00`**: Add Folders, Scenes, Scripts, HACK folder







