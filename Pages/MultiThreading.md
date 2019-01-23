## _Summary_

   Dev kit provid two different ways of using MultiThreading.
   
### _Single Simulation Instance - SingleThreading_

	Simulation run in Unity main thread.

### _Single Simulation Instance - MultiThreading_

    If only one BoidsManager work in scene,
	Change BoidsManager simulation type to MultiThreading.
	Each flock will spawn a thread.
	DemoParrallelFish shows the case.

### _Multiple Simulation Instance - AtomicMultiThreading_

    If more than one BoidsManager work in scene,
	Change BoidsManager simulation type to AtomicMultiThreading.
	Each flock will spawn a thread.
	In this mode, Simulation spatial data is handle more effeciently
	than use MultiThreading for each BoidsManager.
	DemoParrallelFish2 shows the case.

## _Developer View_

All main update call lives in a Flock class.  
Each thread cotains only one flock's update function in order.  
This kind of simple scenario will make the simulation MultiThreading Safe.  
`IDirty` interface also designed to be used for MultiThreading Safe.  
`SetDirty()` first then use `Sync()` function to obtain updated infomation before
the simulation came into flock MultiThreading update stage.
See FlockListMT.cs in detail.  
When use multiple simulation instance in scene.  
MultiThreading is not effecient enough for take advantages of CPU parralle.  
Because `UpdateCellPosition()` is not in parralle compute.  
`UpdateCellPosition()` is the call to update spatial postion for each flock of boids.  
And many flock can inside a single simulation system contains only one spatial grid.  
So `UpdateCellPosition()` itself in not safe for parralle.
But in case there are multiple simulation system in  scene.
`UpdateCellPosition()` is  parralle safe between each system(or essentially each spatial grid).  
Multiple simulation system will increase `UpdateCellPosition()` significantly, Because
the grid cell num increase easily.  
To handle this kind of situation I invented AtomicMultiThreading.
