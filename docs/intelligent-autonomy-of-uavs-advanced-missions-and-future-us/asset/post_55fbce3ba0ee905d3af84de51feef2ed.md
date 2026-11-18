
locations, exchange search results, update the target location probability map to be maintained on each UAV. The UAVs ensure that they do not overlap in their respective search areas to ensure the best search effectiveness. When a target is detected, the finder UAV will assign itself as a manager to assign a target monitoring (tracking) task. Task assignment will be done based on contract net protocol. The cooperative search pseudo-code is presented in Algorithm 26 [38].

- (b) Non-cooperative search can be formulated as the problem of uncertainty reduction by using multiple searchers and obtaining strategies for search route determination using a game theoretical framework.

### Algorithm 26 Cooperative Search

1. **Initialization**: Initialize way-point (entry area of the area of operation), detection probability, and false alarm, then divide the area into cells and set the initial probability of each cell to the largest uncertainty of target existence.

2. **Sampling step**: The UAV takes measurement and updates its probability map, then it shares the probability map with its neighbors.

(a) **If** the target is found **Then** the UAV first checks whether the target is tracked by the other UAVs

(b) **Else** the UAV will assign itself as the leader, prepare and send out an announcement to ask for task assignment proposal. The leader will propose where task assignment is based on contract net protocol. The designated UAVs will switch to the tracking mode.

3. **Way-point planning**: If no target is found, the UAV is kept in search mode. The way-point generation is based on the Lloyd-like gradient descent control law taking into account the probability map, the UAV flight constraints, and multi-UAV collision avoidance.

4. **Way-point based path planning** according to the real UAV model.

5. **Return to Step 2**.

The search mission is subject to a time or distance constraint. The practical interpretation of this constraint could be the limited battery capacity or the presence of time window to perform the mission. Due to this constraint, optimal search paths may not visit every location. Indeed, in some scenarios it is possible that some locations are visited more than once, while other locations are never visited at all. Another task is to find the most likely location of a single object or declare that the object is absent. The goal is either to maximize the probability of detecting the object or to minimize the expected time until a decision about presence or absence of the object is made. In a realistic search problem, there are certain limitations on successfully locating the objects such as imperfect sensor measurements or uncertain knowledge of the search environment. Noisy sensor measurements often include missed detections, i.e., failing to detect an object that is present, and false alarms, i.e., detection of an object that is not present. Local environmental conditions may also affect the number of false alarms and missed detections the sensor observes. When using a UAV's on-board camera to assist wilderness search and rescue operations, factors such as dense vegetation, lighting conditions, shadows, or distance between the camera and the ground can lower the quality of the UAV's aerial view and decrease the probability of detection. This can be attributed to both sensor and human limitations (such as limited attention span and cognitive workload). Partial detection can be represented in the form of a task difficulty map, where a more difficult sub-region on the map has lower probability of detection. Using a task difficulty map enables to integrate geo-referenced and spatial-related sensor constraints into the problem formulation, which supplements traditional sensor modeling methods and potentially improves search performance in real-world search scenarios. Rather than flying long distances or loitering, a fleet of aircraft will maintain a permanent presence at a remote location. Two questions arise:

- 1. At what distance can this presence be maintained?
- 2. At what aerodynamic efficiency shall the aircraft fly during the transits?

The Breguet equations for range and endurance provide a preliminary formula for the range for continuous coverage, in which the aerodynamic coefficients for both transit phases appear. The optimization of these coefficients provides good results: for a given propulsion type and number of aircraft, the lift coefficient for the optimal range for continuous coverage is always a constant multiple of the lift coefficient for the best range [56].

Rather than the range or endurance, however, the performance parameter to be optimized may be the range at which a fleet of N UAVs can maintain continuous coverage, continuously replacing an UAV that is ending its mission with another one arriving from a base. The fleet factor is the ratio between the mission active time or time on station and the mission idle time, which is the sum of the transit times and maintenance time. The system performance will be evaluated through the value of the range (denoted by Dp) at which continuous coverage can be maintained for a given number of UAVs in the fleet. The problem is the optimization of the distance one UAV can fly such that the ratio (TransitTime + TurnaroundTime) / TimeOnstation remains below a certain value, assuming that the transits are performed at the speed corresponding to the best range, so that fuel burn can be minimized for the distance covered.

## Remark 165 The following assumptions can be made:

- 1. The UAVs in the multi-UAV swarm are isomorphic and every UAV can execute search.
- 2. All UAVs fly in a constant altitude with the same constant velocity. Therefore, the mission space can be simplified to be 2-D space.

Given the UAV activity area in 2-D space, the mission area is discretized to a grid map with size of L × W [37].

The search and rescue mission planning in large wilderness areas can be formulated as a mixed integer linear programming optimization problem. The objective is to jointly define, for all agents in a heterogeneous search and rescue team, the search trajectories and the activity scheduling that maximize the coverage of the area. Resulting trajectories consist of sequences of adjacent environment sectors, while activity scheduling specifies the amount of time that each agent should spend searching inside each sector along its trajectory. In practice, the maximization of the overall area coverage might not be the only representing factor of efficiency for mission performance. Other important aspects, common to search and rescue missions, need to be accounted for in order to be able to deal with the complexity of the real-world and to address the needs and the possibilities offered by the presence of a heterogeneous team. Among these aspects, the management of agents’ interactions in terms of spatio-temporal relations represents a challenging issue to the mission planner:

- 1. Provisioning of topological connectivity to support wireless communications (to stream mission updates to a control center);
- 2. Boosting cooperation between the agents (if a human rescuer and a UAV are concurrently exploring closely or overlapping areas, the UAV could augment the rescuer’s view by serving requests for the real-time video streaming of areas selected by the human);
- 3. Increasing safety of agents (at night time, the human agents performing a search in the wilderness might be required to stay relatively close to each other for personal safety reasons); and
- 4. Minimizing negative interferences (different air-scent dogs should be sent out over different, far away areas to avoid disturbing each other).

The search area is discretized into a set of squared environment cells. A uniform cell grid decomposition is considered, and the cells’ set is indicated by C = {c1, ..., cq}. Environment cells also serve as means of evaluating mission status in terms of coverage. The coverage map Cm : C → [0;1] relates cells to numerical values representing the amount of coverage currently required, or the residual need of exploration of each cell. Based on the above cell definitions, the area is further decomposed into sectors, that is, clusters
