## _Summary_
	
This page is left here for log Known Issues.

### _Version 1.0_

ThreadPool used in Parallel may have GC on itself.

Found on Android platform.`NullReferenceException: Object reference not set to an instance of an object  
BoidsDevKit.BoidsManager.Start () (at Assets/Boids/Scripts/BoidsManager.cs:576)`  
BoidsManager will ExecuteInEditMode. And the cached tranform is null.  
Happened only on unity first start sometime. Just remove those error messages will be OK.  


Sometime the Simulation grid gizmo position did not update correctly in editor.  
need to run the editor and then exit running mode.(fixed in 1.01)

Kit Sphere collider 3d only calculate vector2 force.(fixed in 1.01)

AtomicUpdater did not pause FixUpdate when `IsPause = true`.(fixed in 1.01)

### _Version 1.01_

For Android and Linux still have bug in multithread simulaltion mode(found only with unity 2018). Slow down the fixed time step to 0.05 may help.(fixed in 1.02)