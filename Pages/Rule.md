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

## _Developer View_

* IWeightedRule/WeightedRule

Inside rule calculation, only neighbourhood infomation can obtained.

* IWeightedRebelCellRule/WeightedRebelCellRule

This kind of rule is bind  with simulation grid cell.  
Most of time is some of kind of rule only produce force inside certain grid cell.

* IWeightedMultiRebelCellRule/WeightedMultiRebelCellRule

Kind of rule made up multiple WeightedRebelCellRule.  
Most of time used for colliders,  internally, Colliders are call rebel cell.  
Each rebel Cell is a shape with effect distance.
Grid cell inside the shape with effect distance will be affected by the force of  rebel cell.
There are essentially force field inside grid to direct how boid is moving.
