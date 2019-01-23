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

## _Developer View_

BoidsManager.cs

Each BoidsManager is an individual Simulation instance.  
Each simulation instance contains a fixed spatial grid(`ISpatialGrid3D` instance) and a list of flock(`IFlockList` instance).  
Params is the runtime parameter for simulation.  
mXmlString is the xml string for Params to Survive unity's serialization.  
BoidsManager will build the simulation system in `Awake` call.  
Start the first `IDirty Sync()` stage to obtain some unity scene data to simulation system in `Start` call.  
Run the simulation in `FixedUpdate` call.  
Calculate the visual rendering data in `Update`.
(Most of time I update my binding Unity object in `LateUpdate` call.)
All gizmo drawing function also coded in BoidsManager.  
Change the SimulationType will rebuild the whole system.  
