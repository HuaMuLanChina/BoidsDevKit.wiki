## _Summary_

   General param to turnning a flock.

## _Parameters_

### MaxSimulationCount

    A POOL_TRANS flock property.

    The max simulation count of this flock.

    Internal, there is a transform  matrix array created for this flock for rendering.

### SimulationScale

    A POOL_TRANS flock property.

    The scale for rendering.

### Name(ID)

    The name of the flock.
	
	ID is the runtime unqiue identifier. 
	With this ID in FlockPool to find a refer to a flock instance.
	Editor time ID and runtime ID not the same one. 
	Get the runtime ID when use FlockPool.

### NeighbRadius

    Find neighbour inside NeighbRadius.

### NeighbFov

    Find neighbour inside NeighbFov (Field of view).

### ChechEvery?Frame

    NeighbourHood update rate.

### MaxAcc

    The max acceleration for simulation this flock of boids.

### Scale

    Scale the final calculated velocity for moving the boid.

### MaxSpeed

    The max speed of the simulation boids.

### GenLS

    Toggle for generate local space for rendering.

### LSType

    Different Local Space generation method.
[Local Space](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Local-Space)