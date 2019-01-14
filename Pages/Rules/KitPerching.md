## _Summary_

   Produce a steer away force inside a certain area for perching action.

## _Parameters_

### Is Disabled

    Toggle to disable the kit collider.

### Weight Multiplier

    A multiplier used for this collider , the strength of force produced by this collider.

### Effect Distance

    Within Effect Distance, Kit collider will produce a force to help a PBoid 
	
	who want perching go perching. Insider this effect distance  , this PBoid 
	
	will exclusively have Perching force work on it.

### Inner Distance

    After finish perching, 
	
	A PBoid who was leaving the perhcing point and distance 
	
	between the PBoid and perhcing point is larger than Inner Distance

    will receive any other rule force work on it.

### Perching Normal

    The face normal in which dirction the PBoid will go for perhcing perching point.

### M Is Draw Gizmos

    Toggle to draw the Gizmos of this kit collider.

    Red Gizmo is for the Inner Distance Shape.

    Yellow Gizmo if for the Effect Distance.