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
	