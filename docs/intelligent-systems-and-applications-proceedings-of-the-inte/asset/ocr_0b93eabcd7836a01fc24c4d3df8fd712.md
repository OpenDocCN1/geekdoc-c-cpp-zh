$W_t$ is the sum of the weight value, $W_T$ is time weight value, $W_P$ is temperature weight value, $W_R$ is rainfall weight value, $W_S$ is season weights value.

# 3.3 Calculate the intimacy of check-in between friends

To analyze the check-in information between users and friends by dynamic time periods, as shown in Table I. Depending on different intimacy goes 1-5 points. The time zone is divided into five grades for the week(W), month(M), season(S), six months(HY) and more than six months. If it can get intimacy at any time period, and stop to adjust the next time stage. As calculation process is shown in Fig. 3.

![](bbox=[0.15, 0.28, 0.85, 0.52])

Fig. 3. Calculate the intimacy of check-in

$fs(u', u_i)$ is intimacy of user and his friends. $ch_{u_i}^t$ is check-in frequency with friends in the time period(t). $ch_{reg}^H$ is average check-in frequency with friends in the time period(t). For example: the intimacy of $u_1$ is 5, $u_2$ is 3, $u_3$ is 4, $u_4$ is 5.

Table 1. Check-in Record. The number of the table is Check-in times with friends.

| Weeks | $u_1$ | $u_2$ | $u_3$ | $u_4$ |
|---|---|---|---|---|
| 1 | 4 | 0 | 1 | 3 |
| 2 | 1 | 0 | 0 | 0 |
| 3 | 0 | 0 | 2 | 1 |
| 4 | 0 | 1 | 1 | 0 |
| 5 | 2 | 0 | 1 | 0 |
| 6 | 0 | 1 | 0 | 0 |
| 7 | 0 | 1 | 1 | 0 |
| 8 | 2 | 1 | 0 | 0 |
| 9 | 1 | 2 | 1 | 0 |
| 10 | 0 | 2 | 0 | 0 |
| 11 | 0 | 0 | 1 | 0 |
| 12 | 0 | 1 | 1 | 0 |