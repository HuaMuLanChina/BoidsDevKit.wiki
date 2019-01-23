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
	  PBOID also is the subclass of SBOID.
	  _EnergeLevelMin,EnergeLevelMax_ is use to define a internal number EnergeLevel which is the counter of how long the PBOID will fly without perhcing.
	  In Perhcing states PBOID will refill its EnergeLevel.
	  EnergeLevel is reduced by 1 each update when flying and refill at speed 5 each update by default.
	
    * SBOID
	
	  Boid type with 5 frame delayed for rendering. 
	  Use that 5 frames for smoothing.
	  _SmoothType_ is the type of smooothing method used on the 5 frames.