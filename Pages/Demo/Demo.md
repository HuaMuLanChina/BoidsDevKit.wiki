## _Summary_

   Demo scene used to load other demo scene. 
   This demo shows how to correctly release simulation instance persistence static data when changing scene.

## _Hints_

   A Demo Loader script is used to load other scene.  
   `BeforceSceneLoad()` function released the simulation persistence static data.  
   1. Pause all simulation instance(BoidsManager or AtomicUpdater).  
   2. Release pooling object.
   3. Reset all static counter.   