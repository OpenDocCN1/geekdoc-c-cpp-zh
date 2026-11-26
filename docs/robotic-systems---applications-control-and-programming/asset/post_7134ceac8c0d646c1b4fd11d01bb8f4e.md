
The equation (13) leads the arm from the origin positioned in 0° to a position of 18°; on equation (14) the forearm moves from 0° to 30° (Fig. 4). Both segments present null velocities at the beginning and at the end, executing the translation in a time of 10 seconds. The equations (13) and (14) and their respective derivatives are introduced in the dynamic model (12). To determine the inputs τ, it is only necessary to solve the system at a given time. The response provided by Fig. 17 is a set of outputs that are applied to the system and must allow it to be displaced according to the behavior implemented in equations (13) and (14), for each segment. This response is evaluated in the dynamic model (8); the system response is verified in Fig. 18, where the trajectory made by the generalized coordinates is superposed on the desired path defined by the cubic equations. Due to the proximity of each equation, Fig. 19 evaluates the error between them, showing an oscillatory trend of error variation; the maximum difference is of the order of 10^-2.

![](img/0d4685a922a097ef5678003d775e0a5f_210_0.png)

Fig. 17a. Set of forces obtained through equation (8) in each segment

![](img/0d4685a922a097ef5678003d775e0a5f_210_1.png)

Fig. 17b. Response of the system according to the forces

The obtained response in Fig. 17 is desirable, but for tests in other positions following the same cubic behavior, stability problems were found, represented as a leak of the desired path in the system; this is evidenced in Fig. 19, where an attempt is made to move both segments from 0° to the 90° position.

![](img/0d4685a922a097ef5678003d775e0a5f_211_0.png)

Fig. 18. Tracking error in each generalized coordinate

![](img/0d4685a922a097ef5678003d775e0a5f_211_1.png)

Fig. 19. Trajectory deviation for each generalized coordinate in higher movements

This does not mean that flat systems theories cannot be applied to certain positions; only that, for these solutions, flatness does not guarantee tracking and the necessary stability if applied in open loop, as in the cases of the examples seen before. It is necessary, then, to change the focus in order to take advantage of the benefits that flatness offers. This scheme implements a controller that feeds back information from the real state and compares it with the desired output, generating from this difference a control action that finally allows the system to track the desired trajectory with a minimum error; this is done with the implementation of a controller into the system. Called two-degrees-of-freedom control (Fig. 20), any closed-loop system contains a controller and a trajectory generator. The controller modifies the output as a function of the existing error between the actual output and the nominal desired output (Van Nieuwstadt, 1997b). This system actually has three degrees of freedom; such a system contains a higher level that generates the output depending on the desired paths (output trajectory). An intermediate level generates inputs based on these outputs, and finally the lower level stabilizes the system around the nominal trajectory. The uncertainties are variations caused by gravitational, friction forces, and nonlinearities in the models.

![](img/0d4685a922a097ef5678003d775e0a5f_212_0.png)

Fig. 20. Two Degrees of Freedom Control System (Van Nieuwstadt, 1997b)

The solution gives an input trajectory that could be used in the real model. This assumption works in theory; however, some interferences could separate the real behavior from the desired, thus it is necessary to apply a PD feedback control for each generalized coordinate. With this, it is possible to force the manipulator to describe a desired performance.

For the controller in Fig. 20, a feedback law is established (Franc & Agrawal, 2003):

```
r = r + k_p(z_n - x_n) + k_d(\dot{z}_n - \dot{x}_n) (15)
```

Equation (15) ensures that the nominal state Xn follows the desired path Zn, with a correct choice of ky and kz constants. ky generates an action that modifies the inputs from the flatness system control in a proportional form. The derivative constant kz removes variations (oscillations) caused by the corrections in the proportional part. In Fig. 19, jumps are visible in the position ranging from 100° to 800° in a small period of time, so there is an abrupt change in the action of proportional control and consequently oscillations in the model. If each segment has its own control loop, with constants ky=25 and kz=0.5 for the arm segment and ky=2.5 and kz=0.5 for the forearm. The results of the implementation of these values can be seen in Fig. 21. Obtained paths follow very close to the desired paths. Fig. 22 shows the performance of the arm according to the inputs. With this control, it is easier to move the system using other trajectories; any position that is within the manipulator workspace can be parameterized by a polynomial based on differentially flat systems theory, with appropriate requirements. For example, it is required that the arm make a movement oscillating according to a cosine function while the forearm elevates to the 90° position following the same methodology as the previous path behavior; the behavior described in Fig. 23 is obtained.

![](img/0d4685a922a097ef5678003d775e0a5f_213_0.png)

Fig. 21. Trajectory tracking using the controller

![](img/0d4685a922a097ef5678003d775e0a5f_213_1.png)

Fig. 22. System behavior using the inputs defined by flatness

![](img/0d4685a922a097ef5678003d775e0a5f_213_2.png)

Fig. 23. Force behavior obtained according to the cosine function implemented in the arm

![](img/0d4685a922a097ef5678003d775e0a5f_214_0.png)

![](img/0d4685a922a097ef5678003d775e0a5f_214_1.png)

The concept is also applicable to systems with more degrees of freedom; although the equations of motion are more complex, it is possible to obtain path tracking and behaviors. But this implementation presents difficulties: input equations as a function of four outputs are extensive and prevent the possibility of achieving an acceptable result for extensive times. This error forced a resort to the use of a controller. Open-loop systems presented difficulties during tracking. The controller makes imperceptible modifications on the inputs, but enough so that there is a stable trajectory. Fig. 26 visualizes the behavior of one of these desired trajectories for a system that controls the four generalized coordinates. The ability to follow trajectories using differential flatness systems on robotic manipulators depends on the quality of input values. It was found that small changes in these settings offer better performance, proving that the resolution of inputs is an important part of the results.

The tests carried out previously analyzed the models over a time period in increments of 0.01 seconds. But testing with greater increments does not provide appropriate behavior, as can be seen in Fig. 27; this makes it difficult to determine the values of the constants of the controller or even worse, that they do not exist. This restriction to use short times makes it difficult to calculate inputs due to the high consumption of computing resources; therefore, it is necessary to reconfigure a strategy for solving this situation.

![](img/0d4685a922a097ef5678003d775e0a5f_215_0.png)

Fig. 26. Behavior of system for each trajectory; the dashed line describes the actual movement while the continuous line describes the desired trajectory

![](img/0d4685a922a097ef5678003d775e0a5f_215_1.png)

Fig. 27. Behavior model with higher time period; evidence shows a difficulty in following the desired output

## 5. Conclusions

This study gives us the initial phases into the conclusion of a trajectory control for an upper arm exoskeleton. Whilst the forward kinematics study can generate a first view of the system, this mathematical model achieved by means of a morphological study of the human arm gives a first view of the system behavior, with this workspace as a tool to predict the system capabilities as a function of the mechanical restrictions and also the human movements. This is an important implementation of the code developed.
