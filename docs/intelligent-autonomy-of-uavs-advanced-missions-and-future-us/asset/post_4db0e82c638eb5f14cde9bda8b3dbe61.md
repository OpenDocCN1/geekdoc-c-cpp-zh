
certain directions in the graph and providing strategies for on-line re-planning when changes in the graph are detected by the UAV's sensors when performing coverage scenarios.

- 6. Coverage under uncertainty scenarios is useful when the lack of a global localization system such as GPS makes the UAV accumulate drift, and hence a growing uncertainty about its pose. Although the topological representations, such as the adjacency graph, are tolerant to localization error, the performance of coverage algorithms, even if using such representations, is still affected.

- 7. Maximum weighted coverage problem is useful when a limited number of bases should be open such that the combined coverage is maximized [50]. It is also known as the maximal covering location problem.

The swap local search method iteratively improves an initial feasible solution by closing a sub-set of opened bases and opening a different sub-set of bases with strictly increased coverage. The two sub-sets are chosen such that they have the same cardinality. The simplification steps, and the resulting instance transformations, can be characterized as follows:

- 1. Remove unnecessary bases and demand points,

- 2. Create a bijection between bases and demand points,

- 3. Use the inherent symmetry of the coverage problem, and

- 4. Simplify the structure of the instance.

Another classification for coverage can be proposed into three classes: barrier coverage, perimeter coverage and area coverage. Using UAVs needs a coverage path planning algorithm and a coordinated patrolling plan [3]. Perimeter surveillance missions can be approached as a patrolling mission along a defined path: the perimeter. On the other hand, area surveillance missions could be divided in two different problems: an area coverage path planning problem and a patrolling mission along that path. A frequency-based patrolling approach involves the frequency of visits as the parameter to optimize, if the area has to be covered again and again. Coverage path planning tries to build an efficient path for the UAVs which ensures that every point in the area can be monitored from at least one position along the path. The challenge is to maximize the area to cover with a given amount of sensors, assuming a defined coverage range for each sensor.

## 3.4.1 Barrier coverage

Among intruder surveillance applications, barrier coverage is a widely known coverage model to detect intruders. A barrier is a line of sensors across the entire field of interest. The sensing ranges of two neighbor sensors in the barrier are overlapped and thus the intruders are guaranteed to be detected. Barrier coverage minimizes the probability of undetected intruder passing through the arrangement in a static arrangement of UAVs forming a barrier [85].

**Definition 93** A path $P$ is said to be 1-covered if it intercepts at least one distinct sensor.

**Definition 94** A sensor network is said to be strongly 1-barrier covered if:

```
\(P(\text{any crossing path is 1-covered}) = 1\) (3.29)
```

Barrier coverage of sensor networks provides sensor barriers that guard boundaries of critical infrastructures [13]. Many considerations can be taken into account. Some approaches examined **weak/strong barrier** and **k-barrier** in terms of barrier detection capability, others focused on the network lifetime of barriers and attempted to extend a barrier's network lifetime by reducing the number of barrier members. Others were concerned about the cost of barrier construction and took advantage of the mobility of mobile camera sensors to reduce the number of sensors required for barrier construction. The k-barrier detects intruders by constructing k weak/strong barriers. The relationship between the number of sensors required and the success rate of the barrier construction can be analyzed to find the optimal number of sensors to scatter in a random deployment context. Collaboration and information fusion between neighboring sensors reduce the number of barrier members and prolong the network lifetime of barriers using a **sleep-wake-up schedule**.

### 3.4.1.1 Barrier coverage approach

The problem of barrier coverage is classified on the basis of the type of region [100]:

- 1. Barrier coverage along a landmark can be formulated along a line or a point on it. The problem of barrier coverage along line $W$ with direction $\bar{\theta}$ is formulated as follows:

```
\(W = \{p \in \mathbb{R}^2 : u^T p = d_1\}, \bar{\theta} = \beta + \pi/2\) (3.30)
```

where \(u = [\cos \beta, \sin \beta]\) is a unit vector with a given \(\beta \in [-\pi/2, \pi/2]\) measured with respect to x-axis and \(d_1\) is a given scalar associated with W. The UAVs are supposed to make a barrier of length \(L\) from W and are evenly deployed maximizing the length \(L\).

- 2. Barrier coverage between two landmarks. In this problem, a barrier of sensors is supposed to ensure coverage between two landmarks. The problem of barrier coverage between two landmarks $L_i$ and $L_j$ is formulated as follows.

Problem 95 Let u be a unit vector associated with $L_i$ and $L_j$ with u = ($L_j - L_i$) / ||$L_j - L_i$||. The unit vector u = [cos β, sin β]^T for some β ∈ [-π/2, π/2] characterizes the bearing of $L_j$ relative to $L_i$. An associated scalar is also defined as θ = β + π/2. A line L using $L_i$ and $L_j$ is defined as: L = {p ∈ R^2 : ($L_j - L_i$)^T u^⊥ = 0}. n points $h_i$ are defined on L as: Let there be n UAVs and two distinct landmarks $L_1$ and $L_2$. Then, a decentralized control law for barrier coverage between the landmarks is formulated if for almost all initial sensor positions, there exists a permutation {$z_1$, $z_2$, ..., $z_n$} of the set {1, 2, ..., n} such that the following condition holds: $\lim_{k\to\infty}$ ||$p_{z_i}$(kT) - $h_i$||.

The problem of barrier coverage can be categorized on the basis of approaches used:

- 1. **Nearest neighbor rule**: In the basic method, one simply stores each training instance in memory. The power of the method comes from the retrieval process. Given a new test instance, one finds the stored training case that is nearest according to some distance measure, notes the class of the retrieved case, and predicts the new instance will have the same class. Many variants exist on this basic algorithm. Another version retrieves the k-closest instances and bases predictions on a weighted vote, incorporating the distance of each stored instance from the test case; such techniques are often referred to as k-nearest neighbor algorithms. However, the simplicity of this method does not mean it lacks power.

- 2. **Artificial potential field**: The main feature of this approach is its scalar potential field which represents both a repulsive force from obstacles and an attractive force to the goal. Therefore, a UAV's path from its starting position to the goal is found by threading the valleys of the potential field. The principle is quite simple and gives good results in many cases. However, since local minima of the potential are sometimes produced, the UAV is trapped before it can reach the goal in such cases. In addition, the generation of a potential field may require a large computation time in a complicated environment that includes concave objects. However, many possibilities of hybridization exist allowing avoiding this local minima.

- 3. **Virtual force field**: This technique is predicated on the gravitational force field. It lies in the integration of two known concepts: certainty grids for obstacle representation and potential fields for navigation. It is popular because of its simplicity, online adaptive nature and real time prompting.

- 4. **Generalized non-uniform coverage**: This approach may concern the problem of border patrol, or adaptive sampling in 2-D or 3-D environments where the non-uniformity in the sampled field is dominant in
