## _Summary_

   Each different rule will produce different kind of steer force for simulation flocking behavious.
   
   Current implementation is three different kind of different rules.
   
   * WeightedRule
   
     Basic rule to read boid's neighbourhood information to calculation steer force.
	 For example Alignment will read it's neighbour's velocity and try to align self velocity to it.
   
   * WeightedRebelCellRule
     
	 Rule bind itself to take effect inside certain area. This a just for effective calculation.
	 Boundary rule will only calculated on boids inside the boundary effect distance.
	 
   * WeightedMultiRebelCellRule
   
     Rule that mixed up by multiple kit collier.
	 Each kit collider is one kind of WeightedRebelCellRule.
	 Box3D will have multiple Box3D area in the simulation grid. 
	 And simulation boid with WeightedMultiRebelCellRule rule 
	 applied will try to avoid all these box area.
