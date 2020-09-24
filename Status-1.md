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
- [x] **Sounds Work on Both Client and Server**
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




## References

### [Introduction into Godot 3D Physics part 1](https://www.youtube.com/watch?v=SI1bmViq1JA)
- use this for the golf-club
- forces, etc

### [Introduction into Godot 3D Physics part 2](https://www.youtube.com/watch?v=twodQHm0gxw)
- Aiming
- Scoring

### [Godot 3.1: Kinematic to Rigid Body Interaction](https://www.youtube.com/watch?v=C-Sn55e5wnk)
- ***HIGHLY*** important for the hack, this is how I will do things

### [Starting a Simple Physics Game Framework in Godot Engine](https://www.youtube.com/watch?v=LuIOFrkKLH0)

### [Godot - Fixed Timestep Interpolation](https://www.youtube.com/watch?v=LBdkdCffmc0)
- meh.
- may already be integrated into godot. must investigate

### [Godot Multiplayer Server Structure Tutorial | Godot Dedicated Server #2](https://www.youtube.com/watch?v=KC0PuGB98SE)

### [Physics based plane controller - Godot 3.2.2 - RigidBody](https://www.youtube.com/watch?v=k4OwmuHHUyc)

### [Godot 3D high-level multiplayer API w/interpolation demonstration.](https://www.youtube.com/watch?v=zj2N_wIwJlM)
- demos use of interpolation

### [Garry's mod style Physics Gun in Godot Engine (I fail at maths)](https://www.youtube.com/watch?v=0qANLdxsaMc)
- eh... use for later
- especially trap placement

### [[SwordsMasters Devlog - 5] Designing attacks and sending across Network in Godot](https://www.youtube.com/watch?v=9-moCwB1n3g)

### [Intro to Multiplayer in Godot (2): Player Overview (tutorial)](https://www.youtube.com/watch?v=XnkwuOLV2rE)
- WATCH (lifetimes, communication)

### [Rocketschmeers - Godot Multiplayer Network Tutorial](https://www.youtube.com/watch?v=LIK5tRzGAHw)

### [Streaming network sync between worlds (player movement / ship init / etc) - Rusty game Dev in Godot](https://www.youtube.com/watch?v=BlG1rxlg5xs)

### [I Remade My Biopunk Rpg with PS1 Graphics - Thouest Thee Devlog 4](https://www.youtube.com/watch?v=2qB3CNvOoGg)
- note the character controller, breakup into lots of nodes
- also note parenting of items under the `camera`

### [Fugitive 3D Source Code](https://github.com/FugitiveTheGame/Fugitive3D)
- better network code?
- *Very* damn fine good code.
- See the stuff regarding vehicle physics (vehicle == rigidbody, use for golf-ball)
- no idea how to implement this in time for the hack

### [Godot Networking Basics](https://gitlab.com/menip/godot-multiplayer-tutorials/blob/master/NetworkingBasics.md)
- excellent stuff, covers the API in Godot




## Progress
- I'll come back here over time to try and describe how this is going
- **`2020-09-22T16:09:00`**: Cleanup Repos, move files around, have music files to hopefully add to the atmosphere
- **`2020-09-22T16:28:00`**: Fix Wiki, Remove Superfluous sections, add *this* page
- **`2020-09-22T16:41:00`**: Add Folders, Scenes, Scripts, HACK folder
- **`2020-09-23T09:41:00`**: Add References, Review References for Hints on Networked RigidBodies





## RigidBody Player

### [Question : Should I use KinematicBody or Rigidbody . .](https://godotforums.org/discussion/22046/question-should-i-use-kinematicbody-or-rigidbody)
- ***THIS***
- also incredibly useful/helpful

### [3D Character/RigidBody Movement](https://godotengine.org/qa/20080/3d-character-rigidbody-movement)
- note that the player is just a sphere, with a separate animated mesh
- not helpful to some who are on a hill, but is good with inertia
- can we apply this in time for the hack?
### [RigidBody player class walking up stairs?](https://godotforums.org/discussion/19140/rigidbody-player-class-walking-up-stairs)
- notes here
### [Any Way to lock a RigidBody2D's movement in one axis?](https://godotengine.org/qa/12559/any-way-to-lock-a-rigidbody2ds-movement-in-one-axis)
- ugly
### [How can I PROPERLY sync RigidBodies in a 3D multiplayer game?](https://godotengine.org/qa/60362/how-can-i-properly-sync-rigidbodies-in-a-3d-multiplayer-game)
- also ugly



## Misc/DeleteMe
- how to explore transformation of objects over time as a continuous stream?
- how to compile nodes into simplest form (SOA) given scene information?
- how to formalize node relationships into a schematized-DSL?
- how to become a schema-editor and not just a schema-fulfiller?




## RPC Docs
- [High-level multiplayer](https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html)
- [MultiplayerAPI](https://docs.godotengine.org/en/3.2/classes/class_multiplayerapi.html)
- [Godot Networking Basics](https://gitlab.com/menip/godot-multiplayer-tutorials/blob/master/NetworkingBasics.md)
- [Clarification on RPC puppet/master](https://www.reddit.com/r/godot/comments/estrpa/clarification_on_rpc_puppetmaster/)




## RPC Examples

### Instance Terminology
- **ME:** Myself
- **ANYONE:** Someone Else who does NOT have my exact same TYPE
- **INSTANCE:** Someone Else who HAS my exact same TYPE
- **PUPPET:**   Someone Else who HAS my exact same TYPE **AND I CONTROL THEM**
- **MASTER:**   Someone Else who HAS my exact same TYPE **AND CONTROLS ME**

### Call Types
```gdscript
# master/puppet
rpc("stun")       # calls this on every network copy of **myself**
rpc_id(2, "stun") # calls stun on whoever is #2. They MUST be their own master (cannot call on puppets, we don't have the authority to mess with them)

# anyone
rpc_id(2, "stun") # calls stun on whoever is #2 from someplace else
```

### `func`
- **I** can call this on **ME** and this will only affect **ME**.
- **NO-ONE** can call this on **ME**.
- **INSTANCES OF ME** can call this on **THEMSELVES**.
```gdscript
func stun():
    stunned = true

# master/puppet
rpc("stun") # I am stunning myself
# rpc_id(2, "stun") # Illegal, cannot stun my master/puppets

# anyone
# rpc_id(2, "stun") # Illegal, cannot stun someone else
# rpc_id(3, "stun") # Illegal, cannot stun their master/puppets
```

### `remote func`
- **ANYONE** can call this on **ME** and it will affect **ONLY ME**
```gdscript
remote func stun():
    stunned = true

# master/puppet
# rpc("stun") # Illegal, I cannot stun myself
rpc_id(3, "stun") # I am stunning a particular instance of myself

# anyone
rpc_id(2, "stun") # I am stunning *THEM*
rpc_id(3, "stun") # I am stunning this puppet of *THEM*
```

### `remotesync func`
- **AN INSTANCE OF ME** or **I** can call this on **ME** and it will affect **ME** and **THEM**
```gdscript
remotesync func stun():
    stunned = true

# master/puppet
rpc("stun") # I am stunning myself
rpc_id(2, "stun") # I am stunning a particular instance of myself AND myself

# anyone
rpc_id(2, "stun") # I am stunning this instance of *THEM* AND myself
rpc_id(3, "stun") # I am stunning one of their *puppets* AND myself
```

### `puppet func`
- **MY MASTER** can call this on **ME**, and it will affect **ONLY ME**
```gdscript
puppet func stun():
    stunned = true

# master
rpc("stun") # I am stunning every *puppet* of myself
rpc_id(3, "stun") # I am stunning a particular *puppet* of myself

# puppet
# rpc("stun") # Illegal, cannot stun my master
# rpc_id(3, "stun") # Illegal, cannot stun self or anyone who is puppet

# anyone
# rpc_id(2, "stun") # I am stunning them, which then only stuns their puppets? MAYBE?
# rpc_id(3, "stun") # Illegal, can't mess with their puppets
```

### `puppetsync func`
- **MY MASTER** can call this on **ME**, and it will affect **ME** and **MY MASTER**
```gdscript
puppetsync func stun():
    stunned = true

# master
rpc("stun") # I am stunning myself AND every *puppet* of myself
rpc_id(3, "stun") # I am stunning a particular *puppet* of myself AND myself

# puppet
# rpc("stun") # Illegal, cannot call on self or master
rpc_id(3, "stun") # Illegal, cannot call on self or master

# anyone
# rpc_id(2, "stun") # I am stunning them, which then stuns them and their puppets? MAYBE?
# rpc_id(3, "stun") # Illegal, can't mess with their puppets
```

### `master func`
- **MY PUPPETS** can call this on **ME** and it will affect **ONLY ME**
```gdscript
master func stun():
    stunned = true

# master
# rpc("stun") # I cannot stun myself
# rpc_id(3, "stun") # I cannot stun my puppets

# puppet
rpc("stun") # I am stunning my master
# rpc_id(3, "stun") # I cannot stun myself/any puppet

# anyone
# rpc_id(2, "stun") # Illegal, cannot stun them
# rpc_id(3, "stun") # Illegal, can't mess with their puppets
```

### `mastersync func`
**MY PUPPETS** can call this on **ME** and this will affect **ME** and **THE CALLING PUPPET**
```gdscript
mastersync func stun():
    stunned = true

# master
# rpc("stun") # Illegal, cannot call on self
# rpc_id(3, "stun") # Illegal, cannot call on a puppet

# puppet
rpc("stun") # I am stunning my master AND myself
# rpc_id(2, "stun") # Illegal
# rpc_id(3, "stun") # Illegal
```



## RPC Notes

### [Function Decorators](https://docs.godotengine.org/en/3.2/classes/class_multiplayerapi.html#enumerations)

### RPC or RSET
- **`rpc("function", arguments)`:** Call a Function
- **`rset("variable", value)`:**    Set a Variable

### ID
- **`rpc_id(int, "function", arguments)`:** Call this person's function
- **`rset_id(int, variable, arguments)`:**  Set this person's value

### Reliable
- **`rpc()`:** Takes longer, but handles error
- **`rpc_unreliable()`:** No error handling, fast


















