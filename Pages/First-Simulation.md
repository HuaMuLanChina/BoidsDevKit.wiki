## _Steps_

1. Add a Empty GameObject.

2. Attach BoidsManager to it. 

3. Click OpenEditBoidWindow button.

   ![OpenEditBoidWindow](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step3.png)

4. Click Add A Flock button in BoidsEdit window.

   ![addaflock](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step4.png)

5. Under EnvSetup Panel, Set COSLS(X),ROWS(Y),DEPTHS(Z) to 10,10,10, then click ResizeGrid

   ![setgridparam](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step5.png)
   
6. Under Flock GeneralProperties Panel Set Name to  "First Simulation"

   ![setpropertyofflcok](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step6.png)

7. Add Alignment,Cohesion,Separation,Boundary3D rule. Under Alignment Panel, set AlignmentRadius to 10, 
   AlignmentFov to 220, RuleWeight to 1. Under Cohesion Panel, set ConhensionRadius to 10, ConhesionFov 
   to 220, RuleWeight to 0.2. Under Seperation Panel, set SeperationRadius 5, SeperationFov 270, 
   RuleWeight 2.Under Boundary3D Panel, set EffectDistance to (10,10,10), RuleWeight to 5.
   
   ![addingrules](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step7.png)
   
   ![turnruleparameters](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step7.0.png)
   
8. Keep BoidsManager is active selected. Run the Unity Editor.Under Emitter Panel, set the Count to 100, MaxSpeed to 1, Direction to (0.1,0.1,0.2). 
   Click Add Boids to see the simulation result.

   ![step8](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step8.png)
## FinalResult  
   ![finalresult](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/finalresult.png)