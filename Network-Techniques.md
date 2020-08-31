
# Network Techniques

## At the End of the Day
- Nothing matters more than *TIME*
- any of the following techniques don't matter if the delay time between server and client is too extraordinary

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

## Readings
- [Client-Side Lag Compensation](https://en.wikipedia.org/wiki/Lag#Client-side)
- [The Making Of Rocket League](https://www.rockpapershotgun.com/2015/09/02/rocket-league-making-of/)
- [What Every Programmer Needs To Know About Game Networking](https://www.gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/)
- [Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization](https://developer.valvesoftware.com/wiki/Latency_Compensating_Methods_in_Client/Server_In-game_Protocol_Design_and_Optimization)
- [GDC - Networking for Physics Programmers by Glenn Fiedler](https://www.youtube.com/watch?v=Z9X4lysFr64)