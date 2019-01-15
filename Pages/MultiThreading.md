## _Summary_

   Dev kit provid two different ways of using MultiThreading.
   
### _Single Simulation Instance-MultiThreading_

    If only one BoidsManager work in scene, 
	Change BoidsManager simulation type to MultiThreading.
	Each flock will spawn a thread.
	DemoParrallelFish shows the case.
	
### _Multiple Simulation Instance-MultiThreading_

    If more than one BoidsManager work in scene,
	Change BoidsManager simulation type to AtomicMultiThreading.
	Each flock will spawn a thread.
	In this mode, Simulation spatial data is handle more effeciently
	than use MultiThreading for each BoidsManager.
	DemoParrallelFish2 shows the case.
