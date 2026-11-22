the concept of the filling rate. The filling rate \( f = \frac{\mathbb{E}[\sum_{c \in C} d_c]}{mQ} \) indicates the portion of all demands that can be served by all vehicles without replenishment. In the equation above, \(\mathbb{E}[\sum_{c \in C} d_c]\) is the expected total demand and can be approximated by \(\bar{n}_c \cdot |C| \cdot \bar{d}\), where \(\bar{d}\) is the average expected demand of a customer. Since the distribution function \(\Psi_j^s\) assigns expected demands 5, 10, or 15 to customers uniformly with a probability of \(\frac{1}{3}\), the average demand of a customer (\(\bar{d}\)) will be equal to \(10(\frac{5+10+15}{3})\) in all instances. By fixing the filling rate and the vehicle capacity to 10 and 75, respectively, the number of vehicles for each level of customer density \(\Psi_n^s\) can then be obtained by the deterministic filling rate

\( m = \lceil \frac{\mathbb{E}[\sum_{c \in C} d_c]}{f \cdot Q} \rceil = \lceil \frac{\bar{n}_c \cdot |C| \cdot \bar{d}}{f \cdot Q} \rceil = \lceil \bar{n}_c \cdot 15 \cdot 10 \rceil = \lceil 2 \cdot \bar{n}_c \rceil \). (A.1)

In this way, the number of required vehicles for each class of customer density is 2, 3, 7, and 11, respectively. Notice that, according to the expression \(\mathbb{E}[\sum_{c \in C} d_c]\), the expected total demand at each instance will be 100, 150, 230, 330, and 830 for Very Low, Low, Moderate, High and Very High customer demand, respectively.

To determine the duration of each instance for a given instance with the customer density \(\Psi_n^s\) and its associated \(m\), we use the average travel time of vehicles acquired by solving a set of 250,000 realizations of that instance via GP (described in Section 5.1.2). In this process, we assumed that \(L = \infty\). \(Q = 75\), and realizations are randomly sampled from distributions \(\Psi_n^s, \Psi_n^d, \Psi_n^j\). To make the duration limit constraining, we let the duration limit be the average travel time of all vehicles multiplied by 0.75. The resulting duration limits for Very Low, Low, Moderate, High and Very High customer densities are 143.71, 201.38, 221.47, 195.54, and 187.29, respectively. To complete the description of the instance generation, we need to determine the values \(Q\). According to Eq. (A.1), the number of vehicles \(n\) is determined such that when \(Q = 75\), vehicles can serve the total expected demand of all customers. Therefore, there exists a given duration limit, while using smaller capacities (< 75) may increase the frequency of restocking operations, which results in serving fewer customers in a limited time, considering larger vehicle capacities (> 75) may not necessarily affect the performance of vehicles. Therefore, in this experiment, we consider three possible values \(Q = \{25, 50, 75\}\).

To summarize, the instance set \(I\) is obtained by varying the customer density distribution function \(\Psi_n^s \in D = \{Very Low, Low, Moderate, High, Very High\}\) and the vehicle capacity \(Q \in Q = \{25, 50, 75\}\), resulting in 15 different instances. Fixing the customer density distribution also uniquely determines the number of vehicles \(n\) and the time limit \(L\). The rest of the instance parameters are determined by sampling from distributions \(\Psi_n^s, \Psi_n^d, \Psi_n^j\) are kept fixed throughout the experiments. In other words, all instances in this experiment are completely identified by the pair \((\Psi_n, Q)\). Finally, realizations \(\gamma\) of an instance \(i\) are obtained by sampling from distributions \(\Psi_n^s, \Psi_n^d, \Psi_n^j\).

# A.1.2. VRPSD instances

Goodson et al. (2013) used the R101 and C101 instances from Solomon (1987) and took the first \(n\) customers to generate set \(C_0\) with \(n = 25, 50, 75\), and 100. Concerning expected demands, the authors used the deterministic demands provided by the Solomon’s instance to determine the number of vehicles and the duration limit \(L\). The resulting solution of the classical VRP using a heuristic on a vehicle capacity of 100. The resulting number of routes determines \(m\), while a set of three time limits are obtained by multiplying the length of the longest route by 0.75, 1.25, and 1.75, resulting in \(C = \{Short, Medium, Long\}\). The considered duration limits Short, Medium, and Long are 103.15, 171.75, and 240.45, respectively. They also varied the vehicle capacity \(Q\) to take a size in \(Q = \{25, 50, 75\}\). Regarding the distribution functions for the customer demands, they characterized \(\Psi_j\) by an instance identifier \(U\), denoted as the stochastic variability of the demands. The stochastic variability U may have a

value in \(\mathcal{U}' = \{Low, Moderate, High\}\). In particular, \(\Psi_j\) takes the distribution function of \(\{1/2, d, 3d/2\}\) with probabilities \(\{0.05, 0.15, 0.9, 0.05\}\) for Low, \(\{0, d/2, d, 3d/2, 2d\}\) with probabilities \(\{0.05, 0.15, 0.6, 0.15, 0.05\}\) for Moderate, and \(\{0, d/2, d, 3d/2, 2d\}\) with a uniform probability for High stochastic variability, respectively. For details, the reader may refer to Goodson et al. (2013). In consequence, the number of customers for each set \(C_0\) with \(n = 216\) instances are composed of eight different sets of customers (i.e., four fields for the number of customers {25, 50, 75, 100} x two classes of instances {R101, C101}). In particular, for each set of customers with the same locations and expected demands, they did tests on 27 distinct instances.

# A.2. Hyper-parameters and computing facility

The hyper-parameters in Algorithm 2 have been set as follows. We consider a minibatch of 32 experiences (\(|\mathcal{B}| = 32\)) uniformly sampled from the replay memory with a size of 50000, where \(\beta_p = 0.05\). We also replace the target network every 1000 trials (\(\beta_q = 1000\)). For all experiments, we set the discount factor \(\gamma\) to 0.999 (Kallman et al., 2022). The hyper-parameters related to the maximum number of trials (\(Trials\_MAX\)) and the decaying factor for the learning rate (\(\alpha\)) and the exploration factor (\(\epsilon\)) will be specified for each experiment later. In the experiments in Q-C (c) we set \(Trials\_MAX = 10000\) and \(\alpha = 0.001\) and realized \(n = 1.2 \cdot \bar{n}\), where \(\bar{n}\) is the expected total number of customers for that instance. All the procedures have been implemented in python and executed on 3.6 GHz Intel Xeon processors with 64 GB RAM (no GPUs are used).

# A.3. Deterministic formulation

In this section, we present a mathematical formulation for the deterministic version of the VRP-VCSD. Unlike QN-CO, where both customers and demands are stochastic, this formulation assumes that the set of customers is known, and the actual demand is equal to the expected value. Table A.1 presents notations of the deterministic formulation. In order to provide an upper bound for the possible number of trips for a vehicle (\(E\)), we propose a heuristic algorithm, which is illustrated in Algorithm 3. This algorithm computes the total number of trips for a vehicle in the worst case scenario when it visits customers once per trip from closest to farthest in terms of their distance to the depot. This strategy results in the highest number of trips.

```
Algorithm 3: Compute an upper bound for the number of trips of a vehicle E
C is the set of customers in C$_0$ ordered such that $x_{i_0} \le x_{i_1}, \forall i < j$;
\( E \leftarrow 0, i \leftarrow 0, l \leftarrow 0 \);
while \( l \le L \) do
    if \( i + t_{i_0} + t_{i_0} > L \) then
        return \( E \);
    else
        \( l \leftarrow l + t_{i_0} + t_{i_0} \);
        \( E \leftarrow E + 1 \);
        if \( d_i \ge Q \) then
            \( d_i \leftarrow d_i - Q \);
        else
            \( i \leftarrow i + 1 \);
```

\(\max \sum_{i \in N} \sum_{c \in C} \sum_{e \in E} x_i^{c,e}\) (A.2)

\(\text{s.t. } \sum_{j \in N} y_j^{c,e} \le 1 \quad \forall i \in N, c \in C, e \in E\) (A.3)

\(\sum_{i \in N} y_i^{c,e} \le 1; \quad \forall i \in N, c \in C, e \in E\) (A.4)