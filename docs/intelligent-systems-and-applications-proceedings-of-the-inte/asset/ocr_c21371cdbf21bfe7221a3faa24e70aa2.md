![](bbox=[0.14, 0.08, 0.88, 0.33])

# 2.1 Handoff probability prediction

We assume each MS is equipped with a GPS in this work and thus we can easily get the information of the MS about location, speed and acceleration. The probability for predicting the MS's reachable position will be different according to the distance where the MS could move during a period of time. As shown in Fig. 2, it is supposed that the MS will move outward from the location x0 during the next period of time, the probability for predicting the position of the MS M at the end of the next period of time is

$P_t(\alpha) = c_t e^{-u_t \alpha}$, (1)

where $\alpha$ represents the distance that M moves at the end of the next period of time, $u_t$ is the probability distribution as a function of time, and $c_t$ is a predetermined constant.

![](bbox=[0.19, 0.61, 0.81, 0.89])