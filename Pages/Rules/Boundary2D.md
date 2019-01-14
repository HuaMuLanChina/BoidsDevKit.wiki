## _Summary_

   Keep boids move inside a 2D(X,Y) boundary.

## _Parameters_

### Width

    With of the rectangle boundary.

### Height

    Height of the rectangle boundary.

### EffectDistance

    When distance between the boid and boundary border less than the EffectDistance.

    Produce a force to steer back into the boundary.

### Position

    Position of the 2D boundary.

### LockToBoundary

    Make the Width and Height equals to the simulation grid's width and height.

### AutoLockAfterReload

    Automitially update the boundary width and height after reload simulation.

    (click load LoadParamsFromAsset button, run the editor, reload the scence...)

### RuleWeight

    Weight used to compose the final force.