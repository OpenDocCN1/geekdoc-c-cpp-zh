```
M_b : (id, \overline{C}, T_b)
```

```
\overline{C} = \frac{\sum_{i \in N_m} c_i}{|N_m|} * I , \text{ where } I = \begin{cases} 0, \text{without direct Internet access} \\ 1, \text{with direct Internet access} \end{cases}
```

After receives the "Hello" message, GH candidate response the "Bid" message to M-hops neighbors, and each vehicle chooses its GH among GH candidates in the sequence of the following three conditions, as shown in Equation (4),(5),(6).

```
\arg \min_{i \in GH \text{ candidates}} \overline{C}_i
```

```
\arg \min_{i \in GH \text{ candidates have equal } \overline{C}_i} c_i
```

```
\arg \min_{i \in GH \text{ candidates have equal } \overline{C} \text{ and } c} T_{b_i}
```

Hereafter, vehicle only sends it's varied IBI to the GH instead of broadcasting to IBIS if the local planning cannot be done then the GH will forward varied IBIs to IBIS for global planning.

# 3.2 Hierarchical two-level planning

The hierarchical two-level AIBP planning process is done by the interaction between vehicles, GH, and IBIS, which includes lower level GH planning and upper level GH planning. The concept of lower level planning is designed for reducing the messaging overhead and distributed computing; the concept of higher level planning is for the global planning which solves the unsatisfied AIBP requests from local planning. For the experienced suggestion that AP often has short length, GH is given the local AIBP planning work which is done periodically. Vehicle sends bandwidth request to GH instead of IBIS in AIBSA for local planning, as illustrated in Fig. 10, and GH will forward the requests to IBIS for global AIBP planning (which is also done periodically) if they are unsatisfied.

# 4 Simulation and Result

In this work, we use NS [13] to evaluate the performance of our work. In all simulation scenarios, simulated vehicles move on a two directional highway, and the vehicles are randomly positioned. Each vehicle is randomly assigned a speed at the beginning of the simulation, and the assigned speeds do not change during simulation. The parameters for NS2 are illustrated in table 1.