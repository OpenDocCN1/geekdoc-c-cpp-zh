learning and interacting with one another locally to accomplish distributed inference and processing challenges in real time. The nodes relate locally with their neighbors within neighborhoods which are constantly changing due to the mobility of nodes. This leads to a network topology adaptive in nature. Each UAV can be represented as a fish in this school [32].

**Greedy rate** The Greedy rate algorithm actively re-plans the UAV \(a_i\)’s destination based on the estimates \(\hat{v}_{i,t}^{(t)}\). The Greedy rate algorithm is inspired by continuous area sweeping approaches and its pseudo-code is given by Algorithm 24.

```
Algorithm 24 Next Destination of UAV \(a_i\) at Location \(l_\alpha\)
1. if \(c_i = y_t\) then
2. return \(l_0\)
3. end if
4. Compute the rate if \(a_i\) heads home
5. \((r_{best}, l_{best}) \leftarrow \left( \frac{y_t}{t(a_i, l_\alpha, l_0)}, l_0 \right)\)
6. Compute the rate if \(a_i\) visits \(l_j\) then heads home
7. for all \(l_j \in L\) such that \(j > 0\) do
8. \(e_j \leftarrow \sum_{a_k \in A \text{ heading to } l_j} (c_k - l_k)\)
9. \(y'_t \leftarrow max \left( c_i, y_t + max(0, \hat{v}_{j,t+(t(a_i, l_\alpha, l_j))} - e_j) \right)\)
10. \(r' \leftarrow \frac{y'_t}{t(a_i, l_\alpha, l_j) + t(a_j, l_j, l_0)}\)
11. if \(r' > r_{best}\) then
12. \((r_{best}, l_{best}) \leftarrow (r', l_j)\)
13. end if
14. end for
15. return \(l_{best}\)
```

Earmarking can be used to minimize communication among the foraging UAVs. Foraging UAVs tend to have limited computational power and communication bandwidth, to minimize the computational and communication requirements. If communication among foraging UAVs was impossible, it