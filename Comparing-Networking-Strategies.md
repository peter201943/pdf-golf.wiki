



# [Responsibility Delegation](https://en.wikipedia.org/wiki/Distributed_computing)




## [Peer-To-Peer](https://en.wikipedia.org/wiki/Peer-to-peer)


![p2p-network](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/P2P-network.svg/200px-P2P-network.svg.png)


### Designated Validation
- Example
  - ???
- Brief
  - Each participant "owns" part of the physics simulation of the game
    - they are responsible for validating that section of the game
  - Problematic with untrustworthy participants
  - Problematic with laggy or glitchy participants
- Implementation
  - **HARD**
    - requires everyone to act as both a SERVER and a CLIENT, with many puppets from many sources
    - unusual and RARE architecture, hard to find tutorials
- Strengths
  - **OK** in all cases, but unexplored


### [Consensus Validation](https://hackernoon.com/a-hitchhikers-guide-to-consensus-algorithms-d81aae3eb0e3)
- Example
  - BlockChain
  - PlayStation
    - because the hardware is *exactly the same*, some games, such as *Little Big Planet*, can do this
- Brief
  - everyone runs the same simulation and validates each other's game states
  - can be problematic if many participants are untrustworthy and pollute the simulation
- Implementation
  - **HARD**
    - IF need validation, requires voting algorithm
    - requires everyone to act as both a SERVER and a CLIENT, with strange puppets
- Strengths
  - **OK** for **slow** games (*Chess*)
    - gives voting algorithms time to compute
  - **OK** for **simulation-lite** games (*Chess*)
    - simulations can be done using integers or finite states
  - **TERRIBLE** for fast games (*Counter Strike*)
    - voting algorithms require lots of back and forth
  - **TERRIBLE** for anything involving **precision** (*floating point calculations*, *heavy physics*)
    - each peer will have different hardware, producing different results




## [Client-Server](https://en.wikipedia.org/wiki/Client%E2%80%93server_model)


![cs-network](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fb/Server-based-network.svg/200px-Server-based-network.svg.png)


### Headless
- Example
  - *Counter Strike*
- Brief
  - someone is a dedicated MASTER, who controls everyone else's game
    - often this MASTER is not a player
  - everyone is *validated* off of this master
    - means everyone who is not master is not running the **true simulation**
    - we use "client-side-prediction", and other techniques to compensate for this
- Implementation
  - **EASY**
    - tutorials everywhere, most common architecture
- Validation
  - Great in all cases


### Reflective
- Example
  - *Nakama*
- Brief
  - Does **NOT** run **ANY** simulation of **ANY** kind on the server
  - not suitable for physics simulation, as there is no way to validate it
- Implementation
  - **UNKNOWN**
    - is custom designed for *Godot*
    - is NOT popular yet
- Validation
  - NONEXISTANT




