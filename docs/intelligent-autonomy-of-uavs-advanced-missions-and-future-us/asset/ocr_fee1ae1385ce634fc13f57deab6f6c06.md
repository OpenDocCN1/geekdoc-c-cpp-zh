# 5.5.1.2 Distributed estimation and control

This paragraph proposes a distributed estimation and control strategy for cooperative monitoring by swarms of UAVs. The focus is not on the boundary of the region spanned by the particles, but on controlling the (first and second order) geometric moments encoding an action of the swarm to match the moments of the ensemble of particles observed by the UAVs. The word particle refers to any discrete entity belonging to a given ensemble, whose position in the plane has to be tracked over time. The agents have no access to a distribution density function, providing an a priori global measure of information or probability that some event takes place over the region of interest. Sensor measurements are used to learn the distribution of sensory information in the environment, each agent being equipped with a limited-footprint sensor, which allows it to detect only a fraction of the overall particles. Let the position of agent $i$ denoted by $P_i(t) \in \mathbb{R}^3$, the configuration of the $n$ agents is described by using a swarm moment function $f : (\mathbb{R}^3)^n \rightarrow \mathbb{R}^\ell$, assumed to be of the form:

```
$f(P) = \frac{1}{n} \sum_{i=1}^n \Phi(P_i)$ (5.28)
```

where the moment generating function: $\Phi : \mathbb{R}^3 \rightarrow \mathbb{R}^\ell$ is defined as:

```
$\Phi(P_i) = [P_{ix}, P_{iy}, P_{iz}, P_{ix}^2, P_{iy}^2, P_{iz}^2, P_{ix}P_{iy}, P_{ix}P_{iz}, P_{iy}P_{iz}, \dots]$ (5.29)
```

with $\ell = \frac{1}{2}(r+1)(r+2)-1$ where $r \in \mathbb{Z}^+$ is the maximum order of the moments appearing in relation (5.29) and that if $\ell$ moment constraints are specified on $n$ agents, then there is in general a $(2n\ell)$-dimensional algebraic set of swarm configurations that satisfy them. The geometric moments of a team of UAVs are those of an ensemble of discrete particles describing the occurrence of some event of interest to be monitored. The primary objective of the agents is to move so that their final arrangement minimizes the error $f(p)f^*$, where the goal vector $f^* \in im(f)$ defines the desired shape of the formation. $f$ is constant and a priori known to each agent. A proportional integrator average consensus estimator is run by each agent to locally estimate the desired moments of the swarm from the environment data [41].

A network of mobile sensors has demonstrated the ability to enhance sensing flexibility and achieve the mission objective in a shorter time period. Decentralization among the sensors further provides scalability, modularity, and redundancy to the network. This reduces the vulnerability to central server failure, which further enhances the overall system robustness. Some solutions intrinsically exploit the action-perception loop to design autonomous cognitive agents based on recent computational and decision models of the human brain. The search problem can be formulated as a probabilistic information gathering task. Two kinds of probabilistic measures used as the team objective function can be distinguished: