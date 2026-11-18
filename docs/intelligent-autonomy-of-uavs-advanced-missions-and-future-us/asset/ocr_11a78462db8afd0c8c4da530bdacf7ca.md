planning objective is to minimize the path length required to view all of the targets. In addressing problems of this nature, three technical challenges must be addressed:

+   1. Coupling between path segments,
+   2. Utilization of the sensor footprint, and
+   3. Determination of the viewing order of the targets.

For Dubins vehicles, capabilities can be provided by discrete time paths which are built by assembling primitive turn and straight segments to form a flyable path. For this work, each primitive segment in a discrete step path is of a specified length and is either a turn or a straight line. Assembling the left turn, right turn and straight primitives creates a tree of flyable paths. Thus the objective for the path planner is to search the path tree for the branch that accomplishes the desired objectives in the shortest distance. Other parametric curves can be used such as Cartesian polynomials, different kinds of splines, Pythagorean hodograph, etc. [17]. The learning real-time A* algorithm can be used to learn which branch of a defined path tree best accomplishes the desired path planning objectives.

Another example follows.

**Problem 89** _Given a set of stationary ground targets in a terrain (natural, urban or mixed), the objective is to compute a path for the reconnaissance UAV so that it can photograph all targets in minimum time, because terrain features can occlude visibility._

As a result, in order for a target to be photographed, the UAV must be located where both the target is in close enough range to satisfy the camera's resolution and the target is not blocked by terrain. For a given target, the set of all such UAV positions is called the **target's visibility region**. The UAV path planning can be complicated by wind, airspace constraints, dynamic constraints and the UAV body itself occluding visibility. However, under simplifying assumptions, if the UAV is modeled as a Dubins vehicle, the targets visibility regions can be approximated by polygons and the path is a closed tour [63]. Then the 2D reconnaissance path planning for a fixed-wing UAV, also called Dubins vehicle because of its limited curvature, can be reduced to the following:

**Problem 90** _For a Dubins vehicle, find a shortest planar closed tour that visits at least one point in each of a set of polygons. This is referenced to as the **polygon visiting Dubins traveling salesperson problem** (PVDTSP)._

Sampling-based road-map methods operating by sampling finite discrete sets of poses (positions and configurations) in the target visibility regions in order to approximate a polygon visiting Dubins traveling salesperson problem instance by a **finite-one in set traveling salesperson problem** (FOTSP).