BoidsDevKit is some kind of force weigth system live on space Spatial data.  
Boid is the most basic simulation individual.  
Flock is an abstract collection of Boid.  
Rule can be attached to one flock. Boids inside this flock will be affected by the rule.  
Each rule produce one or more steering target factor for the whole flock.  
Each rule comes with a Rule Weight, the strenght of the rule.  
Base the the Rule Weight , find a final one target for each boid.  
Base on some parameter, each frame the boid updating itself moving toward the targe using  
steer method "steering force = desired velocity - current velocity"(see manual concept refer link for detail).  