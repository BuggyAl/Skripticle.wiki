## Description
### The `drawLine()` function draws a line of particles between 2 locations with a specified distance.

## Syntax 
### drawLine(pos1, pos2, particle, distance)
* **pos1**: location
  * The first location of the particle line.
* **pos2**: location
  * The second location of the particle line.
* **particle**: particle
  * The [SkBee particle](https://skripthub.net/docs/?id=4542) to display.
* **distance**: number
  * The approximate distance between each particle.
  * Default: `0.5`

## Example
Draws a line from above the player to (0,0,0) in the world.
```python
function particleFunction(p: player):
	set {_firstLocation} to location of {_p} # set one point to player's location
	set y-coord of {_firstLocation}  to y-coord of {_firstLocation} + 2 # 2 block above player's feet
	set {_secondLocation} to center of location (0, 0, 0, player's world) # set second point to center of world
	drawLine({_firstLocation}, {_secondLocation}, flame, 0.25) # create flame particle line w/ distance of 0.25
```