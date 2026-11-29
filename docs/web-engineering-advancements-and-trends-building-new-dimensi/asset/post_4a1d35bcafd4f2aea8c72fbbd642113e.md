
## Figure 2. Proposed model for consistency management

![](img/cb34da926220bc9a2225f5ac7bf373c8_309_0.png)

bargaining model etc can also be applied to allocate resources and tasks in distributed computing (Buyya, 2002). In our work, we regard a grid as a distributed collection of computing elements (CE's) and storage elements (SE's). These elements are entirely dependent on a network to form a Site. This hierarchical model is composed of two levels (Figure 2), level 0 is charged to control and manage local consistency within each site; level 1 consists in ensuring the global consistency of the grid. The model presented in Figure 2 can be formalized with UML. The corresponding class diagram of UML is illustrated in Figure 3. This figure shows the constituents of our hierarchical model of two levels.

## Figure 3. Class diagram for the proposed model

![](img/cb34da926220bc9a2225f5ac7bf373c8_309_1.png)

## Figure 4. Principal stages of consistency management

![](img/cb34da926220bc9a2225f5ac7bf373c8_310_0.png)

The proposed approach to the management of consistency through three stages:

- Collection of information: to collect information that is a regular on states sites;
- Analysis: permits, based on the information collected, to calculate the various measures to prepare the consistency management process. These measures can inform us about different situations from data grid;
- Decision: from measurements calculated, a decision to trigger the process of consistency management.

The principal stages of global process for consistency management of replicas proposed are defined by Figure 4.

## 4.1 Local Consistency

Local consistency (also called coherence intra-site): we find, in this level, the sites which make the grid. Each site contains CE's and SE's. The replicated data are stored on the SE's and are accessible by CE's via the operations from reading or writing. Each replica attached to additional information is called metadata (Timestamp, indices, versions,...). The control and the consistency management are ensured by representatives elected by a mechanism of election.

The goal of these representatives is to treat the requests of readings and writings coming from the external environment, and also control the degree of divergence within the site, by calculating three measurements (see Table 1): Rate of the number of conflicts per site (\(\tau_i\)), distance within a site (\(D_{local_i}\)), dispersion of version (\(\sigma_i\)). We detect critical situations of one site to meet one of the following cases:

- \(\tau_i >\) Rate of Conflicts number tolerated
- \(D_{local_i} >\) Distance tolerated
- \(\sigma_i > \sigma_m\) tolerance rate for dispersion of versions

| Measure | Definition |
| :--- | :--- |
| \( n_i \) | Number of replicas of same object inside \( Site_i \), |
| \( D_{abs(i)} \) | Version... - Version... of replicas inside \( Site_i \), |
| \( \tau_i \) | Rate of number of conflicts inside \( Site_i \) |
| \( \sigma_i \) | Standard deviation of \( Site_i = \sqrt{1/n_i \sum_{i=1}^n (V_{is} - \overline{V_i})^2} \) Where \( \overline{V_i} \) is average version inside \( Site_i \) |

## 4.2 Global Consistency

This level, is also called coherence of inter-sites, is responsible for global coherence of data in the grid. Each site cooperates with the other sites via the representatives who communicate between them. Two situations can be treated, the first situation corresponds to the competing negotiation, started after the presence of a critical situation of a site. This negotiation proceeds between two groups (group of stable representatives who are not in critical situation and a group of representatives in crisis). This is by a call for tender, where a representative in crisis receives offers of the other stable representatives by providing described measurements above. This representative seeks the representative which has measurements close with his algorithm below (Algorithm 1) described the mechanism to this negotiation:

### Algorithm 1 CALL FOR TENDER

```
1: Calculate \(\tau_i, D_{local_i}, \sigma_i\) / * measurements of \(i^{th}\) representative */
2: candidates \(\leftarrow\) false, Nbr_candidates \(\leftarrow\) 0
3: for all elements of the group of sites in crisis do
4: Representative_a \(\leftarrow\) representative of site in crisis
5: j \(\leftarrow\) 1
6: repeat
7: Representative_b \(\leftarrow\) representative of the stable site
8: if ((|\(\tau_a - \tau_b|\) < \(\epsilon\)) \(\lor\) (|D\(_{local_a}\) - D\(_{local_b}|\) < \(\epsilon\)) \(\lor\) (|\(\sigma_a - \sigma_b|\) < \(\epsilon\))) then
9: Nbr_candidates \(\leftarrow\) Nbr_candidates+1
10: end if
11: j \(\leftarrow\) j + 1
12: until j \(\ge\) Number of elements of the group of stable sites
13: if (Nbr_candidates > 1) then
14: candidates \(\leftarrow\) true
15: Algorithm Negotiation
/* Negotiation of candidates */
16: else
17: Propagation of the updates of the stable site to the sites in crisis
18: end for
```

If there are two or more representative candidates (candidates = true), (see algorithm 1), being able to put the site in crisis in stable state one passes to a negotiation between these candidates. The best of them is that which is more stable, and will proceed after a to update the site in crisis. The second situation corresponds to the co-operative negotiation between the representatives of each site (see Algorithm 2), started by the exhaustion of the period defined for total coherence.

### Algorithm 2 NEGOTIATION

```
1: \(\tau_i, D_{local_i}, \sigma_i\) / * measurements of \(i^{th}\) representative for stable site */
2: winner <- first of all sites stable /* Candidate supposed winner */
3: r_i , D_local_i , sigma_i /* measurements of i'th representative */
4: no_candidate <- false
5: for all representatives - (candidate_winner) do
6: if (r_i < r_winner ) ^ (D_i < D_winner ) ^ (sigma_i < sigma_winner ) then
7: winner <- representative_i
8: end if
9: Winner propagates its updates with the sites in crisis
10: end if
```

For that, two algorithms inspired by the market economy can be used to put all of the replicas in a coherent state:

### Algorithm 3 DUTCH AUCTION

```
1: representative_max <- representative having the most recent version
2: version_reserves /* the average of all vectors of versions */
3: r_i , D_local_i , sigma_i /* measurements of i'th representative */
4: no_candidate <- false
5: for all representatives - {representative_max} do
6: if (r_max > r_i) ∨ (D_local_max > D_local_i ) ∨ (sigma_max > sigma_i) then
7: if version_i <= version_reserves then
8: no_candidate <- true
9: else
10: representative_max <- representative_i
11: no_candidate <- false
12: end if
13: end if
14: end for
15: if (no_candidate = false) then
16: representative_max propagates the updates with the whole of representatives
17: else
18: Algorithm English Auction
19: end if
```

The Dutch auction (Algorithm 3) ensures the quality of service of which the aim is to obtain the most recent replica; it consists in seeking the representative with the largest version and comparing its measurements with those of the other representatives. The aim is to have a representative with less conflicts and divergences, and to compare the version of this representative with the average of all vectors of version. If its version is lower or equal "no_candidate = true" (see Algorithm 3), then we proceed to the Algorithm of English Auction.

### Algorithm 4 ENGLISH AUCTION

```
1: representative_min <- representative having the oldest version
2: version_reserves /* the average of all vectors of versions */
3: r_i , D_local_i , sigma_i /* measurements of i'th representative */
4: for all representatives - {representative_min} do
5: if (r_min > r_i) ∨ (D_local_min > D_local_i ) ∨ (sigma_min > sigma_i) then
6: representative_min <- representative_i
```
