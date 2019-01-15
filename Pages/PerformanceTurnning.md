## _Summary_

   There are several factors need special attention.
   
### _Grid Cell Number_

    The simulation grid dimension which can be checked in EnvSetup panel.
	GridCellNumber = COLS*ROWS*DEPTHS.
	Too many grid number will slow down the simulation.
	
### _Number Of Boids In One Grid Cell_

	Too many boids in one grid cell will slow down the simulation.
	Dev kit update each grid cell individually.
	Too many boids in one grid will make the simulation inefficent.
	Make a good CELL_SIZE in EnvSetup panel.
	
### _MultiThreading_

    Not simulate too many boids in one flock. Instead divide one big flock
    into several and use MultiThreading	or AtomicMultiThreading.
	
### _Simulation Rate_

    In some case, the simulation update rate is not critical for the final result.
	Slow down the Fixupdate rate used by BoidsManager.
	
### _NeighbourHood Update_

    Most of cases, find neighbour boid each update frame is not necessary.
	Under Flock GeneralProperties CheckEvery?Frame is used to define NeighbourHood
	Update time gap.
	
### _SBOID_

    SBOID cache 5 frame of update result. And do some smooth operation on them to
	produce a better smoothed simulation result. In some of case it's hard to gain
	a smooth simulation result even with SBOID.  Use Boid with simple linear smooth
	function may works good(like pos = Mathf.Lerf(LastPos, NewPos)).
	
### _Rendering with GPU Instancing_

	Render large amount of individual use GPU instancing.
	See Demo ParralleFish.

### _Play Animation In Shader_

	Bake animation into vertex channel or texture in order to paly animation when
	use GPU instancing.
	In Demo ParralleFish, fish animation update use keyframe baked in vertex channel
	of fish mesh. With different materialproperty each fish can play different animation.
    