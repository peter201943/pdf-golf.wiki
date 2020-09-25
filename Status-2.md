



## Context
- time: **`2020-09-24 T 19:03:00`**
- people: [widdy, conner, frank, griffin, jake, peter, rex, ryan, tom]




## Gun Joined


## People
- Widchard Faustin
- Tom Trimbur
- Ryan Kelley


### Game Demo
- static link not so good
- some bugs, but hey. IT WORKS
- use two controllers
- local multiplayer


### Game Demo Questions

#### What Was Your Goal?
- very specific movement
- is possible
- worth playing with?

#### Did You Accomplish It? What Was Learned?
- lot of possibilities for fun
- core mechanic is crux of game being fun?
- its cool, but not yet explored enough

#### Challenges?
- vector math
- making stuff feel good
- joints/rods/colliders

#### Lessons/Advice?
- templates are helpful to start, terrible to extend
- peer coding/liveshare fantastic

#### Remote Challenges?
- in-editor auto-completion is better


### Design Doc
- https://docs.google.com/document/d/1oH4W7oh5k_MF0Ho1fCLIzloYsVfvdv410RW8sh8gXqU/edit?usp=sharing


### Design Doc Questions

#### Make the Players Really Different?
- see: https://ben10.fandom.com/wiki/Grudge_Match
- maybe one is **brawler**
  - strong, tough, but melee
  - wants to run up to enemies
- other is **shooter**
  - weak, wants to stay back

#### Make the Environments Rely on the Player's Connection?
- switches
- use other player as grapple/whip
- zip-lines things
- tight spaces
- require player coordination

#### Is the Game/Design There Yet?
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

#### Are the *Design* Bugs Fixable?/Do You See a Future?
- Ryan
  - with more minds, yes
- Widdy
  - compared to the other designs, no

#### Followup to ".."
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




## Griefers Golf


### Questions


#### What was your Goal?/Did you accomplish it?
- multiplayer is working
- most of gameplay not there yet

#### Comments
- ryan
  - this is my personal favorite
  - lot of room to be fun/scope
  - networking will be tough
  - very inspired by this
- Widdy
  - Is fun
  - This game had the furthest departure from what was expected
    - someone is playing golf on pc
    - griefers playing on mobile
  - which way is the game supposed to play

#### porting to mobile?
- may be an entire task for a single person

#### Surprised by the Direction
- Jake
  - game feels *very* different
  - *Attack on Titan* versus *Friendly Golf*
- Peter
  - dichotomy between villagers and golfers
    - golfer griefs villagers by destroying their village
    - villagers grief golfer with traps

#### Warning
- Design versus Implementation Dichotomy is Dangerous
  - professors will *not* like this
  - no relevant prototype to the GDD (where the hell is it?)
- Will be under way more scrutiny
  - Feels very split
  - Will not care about networking
  - "Is it Fun?"
    - Peter
      - limit interaction of golfer and world to golf ball
        - cannot just pick up/hurt/smash players
      - limit interaction of griefer to golfer to traps
    - Ryan
      - *Desperately* needs clarification on paper

#### Networking
- Peter
  - Networking is Difficult, but not impossible
  - found this project, should help immensely
    - https://github.com/FugitiveTheGame/Fugitive3D
- Ryan
  - too hard?
  - Peter
    - mostly just unknowns
- Widdy
  - This is why I was excited for it
  - *Simple Idea*, with *Complex Way of Going About It*
  - **"What is the direction?"**
- Frank
  - large number of people problems/playtesting?
    - quality will be difficult to maintain
  - need to get a server


### GDD
- do we have one?


### GDD Questions

#### *FIND YOUR GDD*




## Project Day Fairer


### Game Demo
- 3D third person view
- dynamic battle menu
- stats indicators
- costs, health, damage
- time travel/tree


### Game Demo Questions

#### What was your goal?
- time travel
- overworld-world travel

#### challenges?
- signals
- theory
- architecture
- asynchrous?
  - ui work

#### Lessons/Advice?
- features are locked to the godot in-engine editor
- can annotate scripts with `class ...`
  - but needs to be done from godot
- when instancing scenes, good way and bad way
  - `new()`: only instantiates scripts
  - `instance()` script and child nodes

#### Fire Emblem Three Houses?
- what other differences were you planning on implementing?
  - (especially regarding time-travel)
  - expand on the time-tree?
- Focus on Combat
- Difference from Save/Load Scumming?
  - make encounters very involved
  - *experimentation* emphasis

#### What does Progression Look Like?
- expect drastic change/nothing defined right now


### Design Doc
- "multi-dimensional play-focus" from time


### Design Questions

#### Definition
- maybe make it a game that parodies strategy/jrpg?

#### Discombobulation Scene (Sherlock)
- or SuperHot planning?
- get same feeling from *learning the bosses* in *Hollow Knight*
  - seems like you are just making it easier
  - how do we make this more interesting/complicated

#### Finite Automata and Hidden State?
- have enemeies with internal state that is affected by actions
- have to "debug" the enemies over time to resolve the state

#### Effects of Time Travel
- Ryan
  - time travel should have consequences
  - (think Undertale remembering your saves)





