## _Summary_

   BoidsManager script is the main simulation system.

## _Parameters_

### MXML Params

    text asset in xml format that takes all simulation parameters.
### SaveParamToAsset

    Save current simulation parameters into MXML Params.
	
### LoadParamFromAsset

    Load and rebuild the simulation system based on MXML Params.

### OpenEditBoidWindow

    Open BoidEdit Window to show all simulation parameters. 

### M Image
    
	An simulation image contains all flock boid infomation like position,velocity,direction....
	
	Image file didn't contains simulation parameters, but simulation result.
	
### mAutoLoadImageOnStart

	Auto load simulation image when scene start.
	
### SaveSimulationImage

    Save current running simulation into a image file.

### LoadSimulationImage

    Load and create boid based on image file into current simulation.

### SimulationType

    How this simulation will be run.
	
	* SingleThreading
	
	  Run simulation in Unity main thread.
	
	* MultiThreading
	
	  Spawn a new thread for each flock.
	  
	* AtomicMultiThreading
	
	  Another kind of MultiThreading model. 
	  When there are multiple simulation(BoidManage) instance in Scene. 
	  This Model will mix all simulation into big one in order to gain better 
	  MultiThread effect.
	