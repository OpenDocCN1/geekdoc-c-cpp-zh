
Modulation m is the highest-rate modulation that the user can receive. There are G multicast groups, and in each group g, there are N^g users, of which N_m^g users are m-modulation users. Every user has its preferred application rate requirement, but the m-modulation users in a group g must receive the same video layers. Hence, the users of group g have the same application rate requirement R_m^g. Video data for each group g is split into L layers, and each layer l has an application rate \lambda^{g,l}. Let \gamma_m be the application rate carried by a single tile with modulation m. Then, a layer l needs \theta_m^{g,l} = \lceil \frac{\lambda^{g,l}}{\gamma_m} \rceil tiles at the physical layer if it is transmitted with modulation m. The decision variable is defined as x_m^{g,l}, which is 1 if layer l for group g is selected to transmit with modulation m; otherwise, the value is 0. In other words, the decision variable shows whether the layer l of video data for group g is selected to transmit with a specific modulation m, and 0 otherwise. Note that an m-modulation user can also receive modulation m' if m' \le m. Therefore, the application rate can be represented as v_m^g = \sum_{l \in L} \theta_m^{g,l} for an m-modulation user in group g, where v_{m'}^g \le v_m^g if m' \le m.

We now define the minimum energy consumption problem on layer-coded video multicast. An OFDMA frame comprises T x K tiles. Let there be |M| possible modulations and |G| multicast groups. Each group g has N_m^g m-modulation users that require application rate R_m^g. The video data for group g is split into L layers, and the application rate of each layer l is \lambda^{g,l}. A single tile carries application rate \gamma_m by using modulation m. The objective of the problem is to find a feasible allocation solution such that the total energy consumption of all users to receive the requested video data is minimized. We state the problem formally as follows:

Minimize $AS = \sum_{\forall g \in G} \sum_{\forall l \in L^g} \sum_{\forall t \in T} \mu_t^{g,l}$ (1)

For optimizing energy consumption, the problem is divided into two subproblems. The first subproblem is determining modulation of the selected layer and assigning available tiles to the selected layer. The scheme Layer Determination Scheme with SVC (LDS) is proposed to solve the first subproblem. The goal of the layer determination scheme is minimizing the total number of requested tiles. The second subproblem is scheduling symbols to minimize energy consumption. A Complementary Matching Algorithm (CMA) is proposed to solve the second subproblem. The goal of the Complementary Matching Algorithm is minimizing the total number of active symbols.

## 3 Layer Determination Scheme with SVC (LDS)

In this section, a layer determination scheme is proposed to determine transmission modulation of the selected layer for SVC. The goal of the layer determination scheme is minimizing the total number of requested tiles. Based on the OFDMA framework, the total number of available tiles of a frame is represented as A. The number of requested tiles is represented as \tau_m^g, on the modulation m of group g. First of all, the value of available tiles is A as T x K, where T is the number of symbols and K is the number of subchannels in a DL subframe. Before calculating the value of received application rate \tau_m^g, the set of used layer L_m^g must be determined for each modulation of each group at lines 3-10 of LDS algorithm. Since the SVC scheme restricts the order of used layer, the determination strategy is choosing the layer from minimum index to maximum index to meet the number of tile requirements. The layer is adopted with increasing order until the tiles requirements $R_m^g$ are fulfilled. The received application rate $\tau_m^g$ is calculated by the element $t$ of input set $T$ for all modulation $m$ of subset $M_g$ and for all group $g$ of set $G$ at line 11 of LDS algorithm.

Step 1 of LDS scheme has provided the set of candidate modulation for tiles assignment at line 12 of LDS algorithm. The candidate modulation $\hat{M}_g$ of group g with maximum utility is determined by Eq.(2).

$$
\bar{m}_g = \arg \max_{m \in M_g} \frac{\sum_{l \in L_g^m} \lambda^{g,l}}{\sum_{l \in L_g^m} \theta_m^{g,l}}, \forall g \in G \tag{2}
$$

Step 2 of LDS algorithm, one requirement $\tau_m^{g*}$ with maximum utility is selected from candidate modulation set at line 13 of LDS algorithm. If the number of available tiles A is more than the required tiles, the number of tiles $\tau_m^{g*}$ is assigned to group g at line 15 of LDS algorithm. The value of available tiles A and the variables $\tau_m^{g*}$ for all layer $l$ in $\mathbb{L}_{\hat{m}_g}^g$ are updated at lines 16-17 of LDS algorithm. The selected $\bar{m}_g$ is removed from $M_g$ and is added into $\bar{M}_g$ at line 18 of LDS algorithm. Where $\bar{M}_g$ notes that the set of modulations with assigned tiles. Then, the procedure of LDS goes to step 3 to update the tile requirement. Otherwise, the assignment process of LDS algorithm is terminated at line 20. If all groups have been met the requirement tiles, the assignment process of LDS algorithm is also terminated at line 23 in step 3 of LDS algorithm. Otherwise, the tile requirements are updated at lines 24-35 of LDS algorithm. In the first place, the maximum modulation $MaxM$ and minimum modulation $MinM$ in $M_g$ need to identify the boundary. If the index of modulation $i \in M_g$ is bigger than $MaxM$, the tile requirements of modulation $i$ are updated in lines 28-30 of LDS algorithm. If the index of modulation $i \in M_g$ is smaller than $MinM$, the tile requirements of modulation $i$ are updated in lines 31-32 of LDS algorithm. Otherwise, the tile requirements of modulation $i \in M_g$ are updated in lines 33-35 of LDS algorithm.

## 4 Complementary Matching Algorithm (CMA)

For minimizing the number of active symbols of each SS, the proposed complementary matching algorithm deals the tiles allocation with initialization and four phases. The input $X = \{x_1, x_2, \dots, x_{|X|}\}$ CMA scheme are produced by LDS scheme. Since the value of input request $x_i \in X$ is $\alpha_i \times K + \beta_i$, the request set X can be split into K subsets by $\beta$ value in initialization phase at line 2. Then, $X = \{X^{(0)}, X^{(1)}, \dots, X^{(K-1)}\}$, where the request subset $X^{(k)}$ denotes that the $\beta$ value of all request $x_i \in X^{(k)}$ is k. The total required symbols T is estimated at line 3. The number of residual tile $|X_{et}|$ at last symbol is estimated at line 4.

The case of $\beta_l + \beta_j = K$ is scheduled in phase 1 of CMA algorithm. The case of $\beta_l + \beta_j = n \times K$ is scheduled in phase 2 of CMA algorithm. After phase 1 and phase 2

### Algorithm 1: Layer Determination Scheme with SVC (LDS)

```
Input: T, K, N = {N_m^g | \forall m \in M_g, \forall g \in G}, R = {R_m^g | \forall m \in M_g, \forall g \in G},
\Theta = {\theta_m^{g,l} | \forall m \in M_g, \forall l \in L^g, \forall g \in G}, \Lambda = {\lambda^{g,l} | \forall l \in L^g, \forall g \in G}
Output: Z = {z_m^{g,l} | \forall m \in M_g, \forall l \in L^g, \forall g \in G}
1 Initialization:
2 Total available tiles : A \leftarrow T \times K
3 determining the set of transmission layer
4 for \forall g \in G do
5 for \forall m \in M_g do
6 L_m^g \leftarrow { }
7 for l = 1 to L do
8 if R_m^g > 0 then
9 R_m^g \leftarrow R_m^g - \lambda^{g,l}
10 \hat{L}_m^g \leftarrow \hat{L}_m^g \cup { l }
11 z_m^g = \sum_{l \in L} \theta_m^{g,l} , \forall m \in M_g and \forall g \in G
12 Step 1: determine the candidate modulation \bar{m}_g of group g that has maximum utility by Eq.(2)
13 Step 2: select one requirement \tau_{\bar{m}_g}^g with maximum utility from candidate modulation set
14 if available tiles A \ge \tau_{\bar{m}_g}^g then
15 assign \tau_{\bar{m}_g}^g tiles to group g
16 A \leftarrow A - \tau_{\bar{m}_g}^g
17 z_{\bar{m}_g}^g \leftarrow 1, \forall l \in \hat{L}_{\bar{m}_g}^g
18 M_g \leftarrow M_g \setminus { \bar{m}_g } ; \hat{M}_g \leftarrow \hat{M}_g \cup { \bar{m}_g }
19 goto step 3
20 else terminate the assignment process
21 Step 3:
22 if all groups have been met the requirement tiles then
23 terminate the assignment process
24 else update the tile requirement
25 MaxM = max { m | m \in \hat{M}_g }
26 MinM = min { m | m \in \hat{M}_g }
27 for \forall i \in M_g
28 if i = MaxM then
29 L_i^g = L_i^g \cup L_{MinM}^g
30 z_i^g = \sum_{l \in L_i^g} \theta_i^{g,l}
31 else if i < MinM then
32 z_i^g = \sum_{l \in L_i^g} (\theta_i^{g,l} - \theta_{MinM}^{g,l})
33 else k = min { m | m \in \hat{M}_g and i < m }
34 j = max { m | m \in \hat{M}_g and m < i }
35 z_i^g = \sum_{l \in {L_i^g \cup L_j^g}} (\theta_i^{g,l} - \theta_k^{g,l})
36 goto Step 1
```
