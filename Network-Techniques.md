
# Network Techniques

## At the End of the Day
- Nothing matters more than *TIME*
- any of the following techniques don't matter if the delay time between server and client is too extraordinary

## Finesse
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
  - on some authority, 

## Products
- [Photon Bolt for Unity](https://www.photonengine.com/en/Bolt)
  - uses client side prediction and trust
  - some indie adoption

## Readings
- [Client-Side Lag Compensation](https://en.wikipedia.org/wiki/Lag#Client-side)
- [The Making Of Rocket League](https://www.rockpapershotgun.com/2015/09/02/rocket-league-making-of/)