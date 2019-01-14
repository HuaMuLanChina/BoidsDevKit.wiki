1. Add a Empty GameObject.

2. Attach BoidsManager to it. 

3. Click OpenEditBoidWindow button.

   ![OpenEditBoidWindow](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step3.png)

4. Click Add A Flock button in BoidsEdit window.

   ![OpenEditBoidWindow](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step4.png)

5. Under EnvSetup Panel, Set COSLS(X),ROWS(Y),DEPTHS(Z) to 10,10,10, then click ResizeGrid

   ![OpenEditBoidWindow](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/First-Simulation/step5.png)
   
6. Under Flock GeneralProperties Panel Set Name to  "First Simulation"

7. Add Alignment,Cohesion,Separation,Boundary3D rule. Under Alignment Panel, set AlignmentRadius to 10, AlignmentFov to 220, RuleWeight to 1. Under Cohesion Panel, set ConhensionRadius to 10, ConhesionFov to 220, RuleWeight to 1. Under Seperation Panel, set SeperationRadius 5, SeperationFov 270, RuleWeight 2.Under Boundary3D Panel, set EffectDistance to (10,10,10), RuleWeight to 3

8. Run the Unity Editor.Under Emitter Panel, set the Count to 100, MaxSpeed to 1, Direction to (0.1,0.1,0.2). Click Add Boids to see the simulation result.
