# 3.4 Rating predict

People who'll be add as friends are mostly the user's relatives, friends and who has common preferences. Table 2 is the intimacy with friends and Table 3 is common score record with friends. To guess the POI of user yet rated. As formula (3):

| User | u1 | u2 | u3 | u4 |
|---|---|---|---|---|
| fs(u, ui) | 5 | 3 | 4 | 5 |

| POI | u1 | u2 | u3 | u4 | u |
|---|---|---|---|---|---|
| I1 | 1 | 4 | 3 | 1 | 2 |
| I2 | 2 | 3 | 1 | 4 | 3 |
| I1 | 2 | 3 | 2 | 4 | ? |

```
PR(u', i) = \frac{\sum_{j=u}^{n} fs(u', u_j) \times R_{u_j(i)}}{\sum_{j=u}^{n} fs(u', u_j)} (3)
```

PR(u', i) is the system guess the user rates item i, fs(u', ui) is intimacy of user and his friends. R(ui, i) is friend ui rates item i. For example: To guess user rates POI (I2) is 3 point as user preference.

# 4 Simulation and Performance Evaluation

We are using java language to write the simulating program, and using the data in the database of wikiggs. To compare the efficiency, we evaluate the recommend error, recommend coverage time and recommend coverage. The simulation parameters are shown in Table 4.

| Parameters | Values (unit) |
|---|---|
| Day_sim | 365 |
| N_user | 500 |
| N_query | 1~10 |
| Score_rating | 1, 2, 3, 4, 5 |
| R_query | 0.5, 1, 2 |
| P_total | 3000 |
| V_user | 5, 50 |
| Top-N | 10 |