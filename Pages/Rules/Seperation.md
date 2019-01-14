## _Summary_

   Keep a certain distance to neighbour boids.

## _Parameters_

### SeperationRadius

    Range radius for seperation

### SeperationFov

    Fov Range for seperation

### Method

    Different method for seperation

    * Default

      Keep seperation with other boids.
  
    * DistanceWeighted

      Keep seperation with other boids using distance as weight.
	  
	  The most nearest boid will produce more powerful seperation force than others.
	  
	* Priority
	
	  Use PerFlockData Seperation Priority to calculate final seperation force.
	  
	  Flock boids with higher priority won't avoid lower priority boids.
	
	* DistanceWeightedWithPriority
	
	  Version of DistanceWeighted with Seperation Priority in count.
  
### RuleWeight

    Weight used to compose the final force.