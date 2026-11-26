![](bbox=[0.14, 0.12, 0.86, 0.37])

Fig. 13. Performance index corresponding to Cartesian trajectory

Finally, in figures 12 and 13 it is shown a performance summarization of the analyzed fault tolerant controllers in terms of joint and Cartesian mean square tool errors, accordingly to equation (21)

```
$rms = \sqrt{\frac{1}{n} \sum_{i=1}^{n} e_i^2}$ (21)
```

Where $e_i$ represents articular trajectory as well as Cartesian errors.

# 10. Conclusions

In this work we presented a performance evaluation of three fault tolerant controllers based on classic control techniques: hyperbolic sine-cosine, calculated torque and adaptive inertia. Those fault tolerant controllers were applied on the first three degrees of freedom of a redundant SCARA-type robotic manipulator. The different system stages were implemented in a simulator developed using MatLab/Simulink software, allowing to represent the robotic manipulator behavior following a desired trajectory, when blocking of one of its actuators occurs. In this way we obtained the corresponding simulation curves. From the obtained results, we observed that the adaptive inertia fault tolerant controller have errors with less severe maximums than the other controllers, resulting in more homogeneous manipulator movements. We noticed that greater errors were produced with the calculated torque fault tolerant controller, both for maximums and rms. Consequently, the best performance is obtained when using the adaptive inertia controller, as shown in figures 14 and 15. It is also remarkable that the hyperbolic sine-cosine fault tolerant controller have a lesser implementation complexity, since it does not require the second derivative of joint position. This can be a decisive factor in the case of not having high performance processors.