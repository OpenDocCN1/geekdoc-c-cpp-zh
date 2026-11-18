In the cone selection phase, APB-GCS runs iteration by iteration to greedily select the candidate cone which covers most unmarked sensors. The selected cone corresponds to a practical charger to be deployed. For a selected cone w, APB-GCS updates the charging demand for every sensor s covered by w and marks the sensor if its charging demand d_s is fulfilled. It is noted that the charging demand update is done by d_i = d_i - ECR(w, s_i, P_tx, G_tx, G_rx, \lambda) and the charging demand fulfillment is verified by checking if d_i \le 0 or not.

```
Algorithm: Adaptive Pair Based Greedy Cone Selection (APB-GCS)
Input: SN, ECD, GP, n, p, R, \theta, P_{tx}, G_{tx}, G_{rx}, \lambda
Output: |C^*|
//Below is the candidate cone generation phase to generate candidate cones
Unmark s_i, s_i \in SN; Let cone set C = \emptyset and C' = \emptyset
for each grid point g do
  S = a sphere centered at g with radius R
  if S covers 1 node s_{a_1} then
    Generate \overline{u_1} = g \overline{s_{a_1}} and add Cone(\overline{u_1}) into C
  else if S covers k > 1, sensors s_{a_1}, s_{a_2}, ..., s_{a_k} then
    Generates \overline{u_1} = \frac{g \overline{s_{a_1}}}{\|g \overline{s_{a_1}}\|}, \overline{u_2} = \frac{g \overline{s_{a_2}}}{\|g \overline{s_{a_2}}\|}, ..., \overline{u_k} = \frac{g \overline{s_{a_k}}}{\|g \overline{s_{a_k}}\|}
    //\overline{u_x} is a vector going from g to s_{a_x}, 1 \le k \le n
    for x = 1, 2, ..., k do
      for y = 1, 2, ..., k do
        if ((\theta(\overline{u_x}, \overline{u_y}) < 2\theta) \wedge (x \neq y)) then
          if (|s_{a_x} Cone(\overline{u_x} + \overline{u_y})| \wedge (\gamma \le k))
            \wedge (|Cone(\overline{u_x} + \overline{u_y})| > |Cone(\overline{u_x})|)) then
            \overline{u_x} = \overline{u_x} + \overline{u_y}; \overline{u_y} = \frac{\overline{u_x}}{\|\overline{u_x}\|}; as shown in Fig. 6 (i)
          else Add Cone(\frac{\overline{u_x} + \overline{u_y}}{2}) into C, as shown in Fig. 6 (ii)
        else if ((\theta(\overline{u_x}, \overline{u_y}) = 2\theta) \wedge (x \neq y)) then
          Add Cone(\frac{\overline{u_x} + \overline{u_y}}{2}) into C, as shown in Fig. 6 (ii)
        else if ((\theta(\overline{u_x}, \overline{u_y}) > 2\theta) \wedge (x \neq y)) then
          Add Cone(\overline{u_x}) and Cone(\overline{u_y}) into C, as shown in Fig. 6 (iii)
//Below is the cone selection phase to select some candidate cones
repeat
  Select cone w covering most unmarked sensors in SN
  Move w from C to C'
  for every sensor s, covered by w do
    d_i = d_i - ECR(w, s_i, P_{tx}, G_{tx}, G_{rx}, \lambda)
    if d_i \le 0 then Mark s_i
until all nodes in SN are marked
```