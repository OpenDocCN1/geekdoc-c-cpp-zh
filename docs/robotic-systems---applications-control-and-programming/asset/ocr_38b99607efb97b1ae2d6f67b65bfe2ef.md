# Performance Evaluation of Fault-Tolerant Controllers in Robotic Manipulators

Claudio Urrea¹, John Kern¹² and Holman Ortiz²
¹Departamento de Ingeniería Eléctrica, DIE, Universidad de Santiago de Chile, USACH, Santiago, Chile
²Escuela de Ingeniería Electrónica y Computación, Universidad Iberoamericana de Ciencias y Tecnología, UNICIT, Santiago, Chile

# 1. Introduction

Thanks to the incorporation of robotic systems, the development of industrial processes has granted a great increase in productivity, yield and product quality. Nevertheless, as far as technological advancement permits a greater automation level, system complexity also increases, with greater number of components, therefore rising the probability of failures or anomalous operation. This can result in operator's hazard, difficulties for users, economic losses, etc. Robotic automatic systems, even if helped in minimizing human operation in control and manual intervention tasks, haven't freed them from failure occurrences. Although such failures can't be eliminated, they can be properly managed through an adequate control system, allowing to reduce degraded performance in industrial processes.

![](bbox=[0.33, 0.57, 0.66, 0.77])

Fig. 1. Performance regions under failure occurrence

In figure 1 we see a scheme showing the different performance regions a given system can adopt when a failure occurs. If the system deviates to a degraded performance region in, presence of a failure, it can recover itself moving into an optimum performance region, or