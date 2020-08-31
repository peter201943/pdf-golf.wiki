
# Network Techniques
- #fixme #refactor

## Readings
- [Client-Side Lag Compensation](https://en.wikipedia.org/wiki/Lag#Client-side)
- [The Making Of Rocket League](https://www.rockpapershotgun.com/2015/09/02/rocket-league-making-of/)
- [What Every Programmer Needs To Know About Game Networking](https://www.gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/)
- [Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization](https://developer.valvesoftware.com/wiki/Latency_Compensating_Methods_in_Client/Server_In-game_Protocol_Design_and_Optimization)
- [GDC - Networking for Physics Programmers by Glenn Fiedler](https://www.youtube.com/watch?v=Z9X4lysFr64)
  - fabulous video covering all of the different techniques
- [How are the ball physics computed with the games netcode?](https://www.reddit.com/r/RocketLeague/comments/3g7uno/how_are_the_ball_physics_computed_with_the_games/ctvz6f5/)
  - how *Rocket League* handles physics and multiplayer
- [Event-driven vs state synchronizing networking model](https://gamedev.stackexchange.com/questions/51522/event-driven-vs-state-synchronizing-networking-model)

## Godot References
- [GDNet3 - ENet in Godot 3](https://github.com/PerduGames/gdnet3)
- [More Networking in Godot](http://kehomsforge.com/tutorials/multi/gdMoreNetworking/)
  - comprehensive tutorial series involving many techniques of networking
- [Snapshot Interplation Demo](https://github.com/empyreanx/godot-snapshot-interpolation-demo)
- [State Synchronization Demo](https://github.com/empyreanx/godot-state-sync-demo)
- Nakama for misc data? (NOT hardcore physics)
- [Meet the Nodes 2017 | Discussion on Godot's online multiplayer API](https://www.youtube.com/watch?v=_-X2YSA6d5k)
- [Godot 3 Tutorial– Networking](https://gamefromscratch.com/godot-3-tutorial-networking/)
  - ***ENET IS BUILT INTO GODOT***
  - [Networking -- Godot 3 Tutorial Series](https://www.youtube.com/watch?v=JuRhRhJ2914)

## Typical Lag Compensation
- *interpolation*
  - take last state known and lerp to the new state
- *extrapolation*
  - use physics to estimate continued trajectory of a player
- *timeout*
  - remove players with too much lag
- *validation cache*
  - don't wait for immediate verification from the server
  - instead, play the game and send out updates
  - have server decide how much slack to cut clients regarding number of actions before validation
  - call this "validation cache"
- *search history*
  - on some authority, record past 1..2 seconds of gameplay
  - use this to determine whether or not actions would have been possible given a particular time and frame

## RTS Multiplayer
- send *Remote Procedure Calls* to each player from each player
- each player must have a copy of every unit
- each unit receives commands and executes them independently on each machine
- extremely dependent upon each game instance behaving exactly the same as each other instance




