

## Context
- time: **`2020-09-24 T 19:03:00`**
- people: [widdy, conner, frank, griffin, jake, peter, rex, ryan, tom]


# Gun Joined


## People
- Widchard Faustin
- Tom Trimbur
- Ryan Kelley


## Game Demo
- static link not so good
- some bugs, but hey. IT WORKS
- use two controllers
- local multiplayer


## Game Demo Questions

### What Was Your Goal?
- very specific movement
- is possible
- worth playing with?

### Did You Accomplish It? What Was Learned?
- lot of possibilities for fun
- core mechanic is crux of game being fun?
- its cool, but not yet explored enough

### Challenges?
- vector math
- making stuff feel good
- joints/rods/colliders

### Lessons/Advice?
- templates are helpful to start, terrible to extend
- peer coding/liveshare fantastic

### Remote Challenges?
- in-editor auto-completion is better


## Design Doc
- https://docs.google.com/document/d/1oH4W7oh5k_MF0Ho1fCLIzloYsVfvdv410RW8sh8gXqU/edit?usp=sharing


## Design Doc Questions

### Make the Players Really Different?
- see: https://ben10.fandom.com/wiki/Grudge_Match
- maybe one is **brawler**
  - strong, tough, but melee
  - wants to run up to enemies
- other is **shooter**
  - weak, wants to stay back

### Make the Environments Rely on the Player's Connection?
- switches
- use other player as grapple/whip
- zip-lines things
- tight spaces
- require player coordination

### Is the Game/Design There Yet?
- widdy
  - game is too simple
  - mechanic not engaging enough for long periods of time
  - requires greater attention to level-design detail
- ryan
  - not enough spark
  - does not satisfy the game's core
- tom
  - no big pull
  - genre is hard to sell?

### Are the *Design* Bugs Fixable?/Do You See a Future?
- Ryan
  - with more minds, yes
- Widdy
  - compared to the other designs, no

### Followup to ".."
- Griffin
  - not going to be busy the entire 9 months
  - Widdy
    - cci/digm schedules do NOT align
    - despite whatever Rob wants
- Peter
  - Just Add more features?
    - Especially Level-Specific Features
      - Interactables
  - Add Networking?
    - Will be lots of work
  - Procedural Generation?
    - Lots of work




# Griefers Golf


## Game Demo Questions


### What was your Goal?/Did you accomplish it?
- Multiplayer is working
- Very little gameplay present

### Comments
- Ryan
  - This is my personal favorite
  - Lot of room to be fun/scope
  - Networking will be tough
  - Very inspired by this
- Widdy
  - Is fun
  - This game had the furthest departure from what was expected
    - Someone is playing golf on pc
    - Griefers playing on mobile
  - Which way is the game supposed to play

### porting to mobile?
- May be an entire task for a single person

### Surprised by the Direction
- Jake
  - Game feels *very* different
  - *Attack on Titan* versus *Friendly Golf*
- Peter
  - Dichotomy between villagers and golfers
    - Golfer griefs villagers by destroying their village
    - Villagers grief golfer with traps

### Warning
- Design versus Implementation Dichotomy is Dangerous
  - Professors will *not* like this
  - No relevant prototype to the GDD (where the hell is it?)
- Will be under way more scrutiny
  - Feels very split
  - Will not care about networking
  - "Is it Fun?"
    - Peter
      - Limit interaction of golfer and world to golf ball
        - Cannot just pick up/hurt/smash players
      - Limit interaction of griefer to golfer to traps
    - Ryan
      - *Desperately* needs clarification on paper

### Networking
- Peter
  - Networking is Difficult, but not impossible
  - Found this project, should help immensely
    - **https://github.com/FugitiveTheGame/Fugitive3D**
- Ryan
  - Too hard?
  - Peter
    - Mostly just unknowns
- Widdy
  - This is why I was excited for it
  - *Simple Idea*, with *Complex Way of Going About It*
  - **"What is the direction?"**
- Frank
  - Large number of people problems/playtesting?
    - Quality will be difficult to maintain
  - Need to get a server


## GDD
- do we have one?


## GDD Questions

### *FIND YOUR GDD*




# Project Day Fairer


## Game Demo
- 3D third person view
- Dynamic battle menu
- Stats indicators
- Costs, health, damage
- Time travel/tree


## Game Demo Questions

### What was your goal?
- Time Travel
- Overworld-to-World Travel

### challenges?
- signals
- theory
- architecture
- asynchrous?
  - ui work

### Lessons/Advice?
- Features are locked to the godot in-engine editor
- Can annotate scripts with `class ...`
  - But needs to be done from godot
- When instancing scenes, good way and bad way
  - **`new()`:** only instantiates scripts
  - **`instance()`:** script and child nodes

### Fire Emblem Three Houses?
- What other differences were you planning on implementing?
  - (especially regarding time-travel)
  - Expand on the time-tree?
- Focus on Combat
- Difference from Save/Load Scumming?
  - make encounters very involved
  - *experimentation* emphasis

### What does Progression Look Like?
- Expect drastic change/nothing defined right now


## Design Doc
- "multi-dimensional play-focus" from time


## Design Questions

### Is this a Strategy Game?
- maybe make it a game that parodies strategy/jrpg?

### Discombobulation Scene (Sherlock)?
- or *SuperHot* planning?
- get same feeling from *learning the bosses* in *Hollow Knight*
  - seems like you are just making it easier
  - how do we make this more interesting/complicated

### Finite Automata and Hidden State?
- Peter
  - have enemies with internal state that is affected by actions
  - have to "debug" the enemies over time to resolve the state

### Effects of Time Travel?
- Ryan
  - time travel should have consequences
  - (think *Undertale* remembering your saves)

### Time Travel Not Important/That Drastic?
- Ryan
  - (as opposed to save scumming)

### This is Just Bash Scripting!?
- Peter
  - its like piping one command into another
  - altering it
  - going back in time (`up-arrow`) to mess with different compositions

### Balancing Time Travel and Grind?
- Widdy
  - Probe the enemies, see what they will do
  - Felt like fights will need to be incredibly hard
  - How to avoid getting lost in time travel?
  - Not having a time-travel draw-back

### Idea is Intimidating?
- Ryan
  - Strategy is already hard to design for
  - Especially turn order, going backwards and forwards
  - Coming up with good *play* systems will be major work

### Future Programmer Work?
- Peter
  - see work with implementing a proper database
- Jake
  - Each battle is a programming assignment.
- Peter
  - Sounds like a lot of design and a little programming.
  - But no big features?
- Widdy
  - More gradient, less pass/fail (compared to golf)



# Unrelated Questions

### Scope
- Frank
  - How big is this thing supposed to be?

### How is work supposed to be broken up?
- CCI v DIGM thing again

### Have Art Directions been Set?
- nobody knows (where are the artists?)

### Negotiating Reservations
- Widdy
  - Find an easier way to do networking (Peter)
  - Find more mechanics (**GJ**)




# Final


## What Games Are People Most Interested In?


### Conner
- *PDF*
- more varied work/less physics

### Frank
- *split*
- **PDF** or **GJ**
- *GG* seems tedious
- more aspects to work on in *PDF*/*GJ*

### Griffin
- *Any*
- **GG**
- most potential, hardest to work on

### Jake
- **PDF**
- (2. **GJ**)
- networking is not my concern
- *GG* in same vein as *Rag-Ball*
- real-time multiplayer physics team sports play

### Peter
- *Any*
- I just want to make you guys happy
- Seems like I murdered your game (Jake, *GG*)
- Abstract State Machines will be emphasis of *PDF*

### Rex
- **PDF**

### Ryan
- **don't know**
- **GJ** or *GG*
- conflicted, they all have problems
- scope is too big/AAA idea?!?!
- esp. *PDF*
- *PDF* has potential for diversity
- but also higher risk
- been doing a lot of board-game/turn-based play

### Tom
- **PDF**

### Widdy
- **PDF**
- very easy to iterate on
- dont want to crunch
- (does not see iterability in GG)








