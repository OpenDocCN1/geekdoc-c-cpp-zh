
### Definition 66 A Markov decision process (MDP) is defined in terms of the tuple $\langle S, A, T, R \rangle$, where:

- 1. S is a finite set of environmental states.
- 2. A is a finite set of actions.
- 3. T: S x A -> S is the state transition function. Each transition is associated with a transition probability T(s, a, s'), the probability of ending in state s', given that the agent starts in s and executes action a.
- 4. R: S x A -> S is the immediate reward function, received after taking a specific action from a specific state.

### Definition 67 A particular finite Markov decision process is defined by its state and action sets and by the one-step dynamics of the environment. Given any state s and action a, the probability of each possible state, s', is

```
P_{s's}^a = \text{Prob}\{s_{t+1} = s' | s_t = s, a_t = a\} \quad (2.39)
```

where $P_{s's}^a$ represents transition probabilities and t denotes a finite time step.

In the Markov decision process, the value of $P_{s's}^a$ does not depend on the past state-transition history. The agent receives a reward r every time it carries out the one-step action. Given any current state s and action a, together with any next state s', the expected value of the next reward is

```
R_{s's}^a = E[r_{t+1} | s_t = s, a_t = a, s_{t+1} = s'] \quad (2.40)
```

where $P_{s's}^a$ and $R_{s's}^a$ completely specify the dynamics of the finite MDP.

In the finite MDP, the agent follows the policy $\Pi$. The policy $\Pi$ is a mapping from each state s and action a to the probability $\Pi(s, a)$ of taking action a when in state s. In the stochastic planning calculation, based on the MDP, the policy $\Pi$ is decided so as to maximize the value function $V^\Pi(s)$. The $V^\Pi(s)$ denotes the expected return when starting in s and following $\Pi$ thereafter. The definition of $V^\Pi(s)$ is

```
V^\Pi(s) = E_\Pi \left[ \sum_{k=0}^\infty \gamma^k r_{t+k+1} | s_t = s \right] \quad (2.41)
```

where $E_\Pi$ denotes the expected value given when the agent follows the policy $\Pi$ and $\gamma$ is the discount rate $0 < \gamma < 1$. If the values of $P_{s's}^a$ and $R_{s's}^a$ are known, dynamic programming is used to calculate the best policy $\Pi$ that maximizes the value function $V^\Pi(s)$. When the values of $P_{s's}^a$ and $R_{s's}^a$ are unknown, a method such as on-line reinforcement learning is useful in obtaining the best policy $\Pi$ in the learning environment [26]. After the planning calculation is finished, a greedy policy that selects action value a that maximizes $V^\Pi(s)$ is optimal.

### Definition 68 A path through an MDP is a sequence of states, i.e.,

\(\omega = q_0 \xrightarrow{(a_0, \sigma_0^{20}(q_1))} q_1 \longrightarrow \dots q_i \xrightarrow{(a_i, \sigma_i^{2i}(q_{i+1}))} \dots \quad (2.42)\)

where each transition is induced by a choice of action at the current step \(i \ge 0\). The \(i^{th}\) state of a path \(\omega\) is denoted by \(\omega(i)\) and the set of all finite and infinite paths by Path\(^{fin}\) and Path, respectively.

A control policy defines a choice of actions at each state of an MDP. Control policies are also known as schedules.

## 2.6.3 Human-UAV Team

Human-robot interface (HRI) takes into account the asymmetric, two-way nature of the awareness relationship, as well as the fact that teams of people may be working with teams of robots with different needs [27]. Treating humans' understanding of UAVs and other team members separately from UAVs' knowledge of humans and other UAVs results in a definition tailored to humans' and UAVs' distinct needs. Similarly, a definition that concentrates on locations, identities, activities, stats, and surroundings is not dependent upon a particular UAV implementation. The HRI awareness definition, however, does not meet the third criterion: that of specificity to the UAV domain. Major advances are still needed in sensors and sensor interpretation to facilitate lower level situation awareness activities so that the operator will have a higher level situation awareness; and that ways must be found to facilitate appropriate communication to support productive team processes. Human-robot interaction should not be thought of in terms of how to control the UAV, but rather as how a team of experts can exploit the UAV as an active information source [66].

### Definition 69 Situation awareness (SA) is the perception of the elements in the environment within a volume of time and space, the comprehension of their meaning, and the projection of their status in the near future.

People directly controlling the UAV, whether directing the flight controls or the sensor controls, are in the operator role; pilots of manned aircraft in the vicinity are peers to UAV operators, and air traffic controllers are in a supervisory role since they direct the activities of both pilots and UAV controllers. The operators of the UAV ground control stations will have the greatest need for awareness about the UAV, but the air traffic controllers responsible for directing UAVs in their airspace and pilots of manned aircraft in the UAV's vicinity also have awareness needs regarding UAVs. The physical separation of the crew from the aircraft presents challenges to the effective design of the UAV control station. Numerous human factors issues such as system time delays, poor crew coordination, high workload, and reduced situational awareness may have negative effects on mission performance. When on-board an aircraft, a pilot and crew receive a rich supply of multi-sensory information instantaneously regarding their surrounding environment. UAV operators, however, may be limited to a time-delayed, reduced stream of sensory feedback delivered almost exclusively through the visual channel [10].

### 2.6.3.1 Human–UAV Interaction

Autonomy is a capability that enables the joint human-machine system to accomplish a given mission. Although significant achievements have been made in autonomy, most autonomous systems still rely on human intervention to some degree due to their incapability to handle complex, uncertain, and dynamically changing tasks. The true value of autonomy is to extend and complement human capability. The collaboration between humans and autonomous systems will bring out the best capabilities. To fully realize the potential of collaborative robots, the correctness of the software with respect to safety and functional requirements needs to be verified. HRI systems present a substantial challenge for software verification, the process used to gain confidence in the correctness of an implementation, i.e., the UAV's code, with respect to the requirements. The UAV responds to an environment that is multi-faced and highly unpredictable. Formal methods can achieve full coverage of a highly abstracted model of the interactions, but are limited in the level of detail that can practically be modeled. Robotic code is typically characterized by a high level of concurrency between the communicating modules that control and monitor the robot sensors and actuators, and its decision making. Coverage-driven verification (CDV) can be used for the high-level control code of robotic assistants, in simulation-based testing. CDV is a systematic approach that promotes achieving coverage closure efficiently, i.e., generation of effective tests to explore a system under test, efficient coverage data collection, and consequently efficient verification of the system under test with respect to the requirements [3].

### Interaction awareness

For each human m of all M humans, and for each UAV n of all N UAVs working together on a synchronous task, human-UAV interaction awareness consists of four parts:

- 1. Human-UAV interaction awareness: the understanding that m has of: N identities, current 3-D spatial relationships between N and other objects (points on Earth, other aircraft, terrain, and targets, if applicable), predicted future 3-D spatial relationships, weather near N, health of N, other (non-health related) status of N, the logic used by N when acting on M commands, N missions, their progress towards completing their missions, and the trust m has for each of these items.
- 2. Human-human interaction awareness: the understanding that m has of the locations, identities, and activities of M.
