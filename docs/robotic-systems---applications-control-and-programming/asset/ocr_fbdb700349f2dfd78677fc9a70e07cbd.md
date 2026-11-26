level generates inputs based on these outputs, and finally the lower level stabilizes the system around the nominal trajectory. The uncertainties were variations caused by the gravitational, friction forces, and nonlinear in the models.

![](bbox=[0.196, 0.172, 0.803, 0.421])

Fig. 20. Two degree of Freedom Control System (Van Nieuwsdtadt, 1997b)

The solution gives an input trajectory that could be used into the real model. This assumption works in theory, however some interferences, could separate the real behaviour of the desired, thus, is necessary to apply a PD feedback control into each generalized coordinate, with this, is possible to enforce the manipulator to describe a desired performance.

For the controller in Fig. 20 is established a feedback law (Franc & Agrawal, 2003):

```
r = r + k_p(z_n - x_n) + k_d(\dot{z}_n - \dot{x}_n) (15)
```

Equation (15) ensures that the nominal state Xn, follow the desired path Zn, over a correct choice of ky and kz constants. ky generates an action that modifies the inputs from the flatness system control in a proportional form. The derivative constant kz, removes variations (oscillations) caused by the corrections in the proportional part. In Fig. 19 are visible the jumps in the position ranging from 100° to 800° in a small period of time, so hopefully abrupt change in the action of proportional control and consequently oscillations in the model. If each segment has its own control loop, with the constant ky=25 and kz=0.5 for the segment of the arm and ky=2.5 and kz=0.5 to the forearm. The results of the implementation of these values can be seen in Fig. 21. Obtained paths follow very near to the desired paths. Fig. 22 shows the performance of the arm according the inputs. With this control, is easier to move the system using others trajectories, any position that is within the manipulator workspace, can be parameterized by a polynomial for then of differentially flatness systems theory, appropriate requirements. For example, is required that the arm makes a movement oscillating from a cosine function while the forearm elevate to 90° position following the same methodology of the previous path behavior, is obtained the behavior described in Fig 23.