## _Summary_

   Emitter UI interface for boids emitting.

## _Parameters_

### Count

    Count to emit.

### MaxSpeed

    MaxSpeed of boids going to emit.

### Position

    The born position of boids.

### Direction

    The born direction of boids.

### Type

    The born type of the boids.

    * BOID
	
	  The most simple boid type for simultion.
	
    * PBOID
	
	  Boid type can apply perching rule.
	
    * SBOID
	
	  Boid type with 5 frame delayed for rendering. 
	
	  Use that 5 frame for smoothing.
	
	  Current implimentation is a Cubic smoothing method.