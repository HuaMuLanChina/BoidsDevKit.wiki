## _Summary_

   Flock is an abstract collection of boids with same steering behaviour.

## _Parameters_

   ![Flock](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/Flock/Flock.png)

### 1th-ToggleBox,IntField

    Toggle for draw the cone shape boid handler.

	And IntField is the size of the handler.

### 2th-ToggleBox,IntField

    Toggle for draw smoothed boid handler, that is for PBOID.

	PBoid 5 frame delayed boid handler with cyan color.

### 3th-ToggleBox,IntField

    Toggle for draw current acceleration in red color.

### enumPopup

    Type selector for this flock.

    * GERNERAL

	  The default flock type.

    * POOL_TRANS

	  Flock type which internally generate an array of transform matrixs

	  for effective batch rendering like(GPU instancing);

## _Developer View_

A collection of boids and rules.
Boid in this flock will follow the rules its attached.  
Main simulation calculation
* `UpdateCellRuleDynamicData()`

Rule bind with spatial data need to calculate the binded spatial data first.

* `UpdateBoidNeighbs()`

Find neighboors for each boid in the simulation grid, not only in this flock.
In this way, flock can have interaction with each other.

* `UpdateBoidAccordingToRules()`

Calculate the force factor base on rule attached to this flock.

* `UpdateSteering()`

Update the boid postion, direction, acceleration...etc based on result calculated by `UpdateBoidAccordingToRules()`. Only update simulation data in this process.

* `UpdateBoidPosition(float t)`

Update the boid visual info based on result calculated by `UpdateSteering()`. Visual info like mVisualPosition is only used for rendering.


There are also PerIDInstanceClassBase,PerIDInstanceValueBase,PerIDInstanceInterfaceBase
used for store per flock data.  
They can be referred in rule calculation or somewhere.
