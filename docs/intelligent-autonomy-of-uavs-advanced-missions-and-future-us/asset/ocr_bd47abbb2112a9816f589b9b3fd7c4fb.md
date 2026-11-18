around 100):

$z_n = \frac{1}{n^{1/\alpha}} \sum_{k=1}^n v_k$ (4.83)

requiring two independent random variables $a, b$ having a normal Gaussian distribution from this non-random transformation $v = \frac{a}{|b|^{1/\alpha}}$

+   2. The basic idea of the potential field method is that the UAV is attracted towards searching target while being repulsed by the known obstacles. To improve the dispersion process during deployment, the repulsion forces among UAVs are used. A repulsive field can be proposed as:

$U_{rep}(q) = \begin{cases} \frac{1}{2} k_{rep} (\frac{1}{\rho(q)} - \frac{1}{\rho_0}) & \text{if } \rho(q) \ge \rho_0 \\ 0 & \text{otherwise} \end{cases}$ (4.84)

where $k_{rep}$ is a scaling factor, $\rho(q)$ is the minimal distance from $q$ to the adjacent UAV and $\rho_0$ the threshold value of the distance. This leads to the repulsive force:

$F_{rep}(q) = \begin{cases} k_{rep} \frac{1}{\rho^2(q)} (\frac{1}{\rho(q)} - \frac{1}{\rho_0}) & \text{if } \rho(q) \ge \rho_0 \\ 0 & \text{otherwise} \end{cases}$ (4.85)

This approach has the advantage that it does not require a centralized control or localization system, and therefore scales the possibility to apply very large number of UAVs. An alternative macroscopic model to the Levy flight model is the intermittent search model that views foraging in two alternating phases. In the first phase, the animal performs a local Brownian search, and in the second phase the animal performs a ballistic relocation. In both the Levy flight and intermittent search models, the key macroscopic observation is that the animal performs a local exploration for some time and then moves to a far-off location. In animal foraging, the energy aggregated from a patch can be thought of as the reward from the patch, and the animal's objective is to maximize intake energy rate, while minimizing expenditure in time and energy. In robotic foraging, the UAV searches an area, and the reward is the aggregated evidence. Analogous to the animal, the UAV's objective is typically to maximize evidence collected, while minimizing expenditure of time and energy. The multi-armed bandit problem models the foraging objective in optimal foraging theory well and the associated block allocation strategy captures the key features of popular macroscopic search models [90].

# Fish school

The UAVs, just like fish, forage when in search of a target. The team of UAVs can behave/respond just like a school of fish in search of food, thus the fish prey algorithm can be used. It uses the concept of adaptive networks and adds mobility as another attribute. The adaptive network is strongly connected and examined from the viewpoint of a group of nodes capable of