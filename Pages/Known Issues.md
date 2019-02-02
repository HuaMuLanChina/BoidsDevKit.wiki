## _Summary_
	
This page is left here for log Known Issues.

### _Version 1.0_

ThreadPool used in Parallel may have GC on itself.

`NullReferenceException: Object reference not set to an instance of an object  
BoidsDevKit.BoidsManager.Start () (at Assets/Boids/Scripts/BoidsManager.cs:576)`  
BoidsManager will ExecuteInEditMode. And the cached tranform is null.  
Happened only on unity first start sometime. Just remove those error messages will be OK.  


Sometime the Simulation grid gizmo position did not update correctly in editor.  
need to run the editor and then exit running mode.