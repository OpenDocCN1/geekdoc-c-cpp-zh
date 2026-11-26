
We found the results from the controller evaluation very promising (Section 3.2). The application environment has been scaled up significantly in comparison to previous work (Billing et al., 2011) and we are now able to perform learning in a fairly realistic setting. When observing these results one should remember that PSL does not solve a spatial task. There is no position sensor or internal map of the environment and the robot is still able to navigate from almost any position in the environment, to a specific target location. The goal is better described as an attractor in a dynamic system, where the robot in interaction with the environment finally reaches a stable state in front of the TV (Figure 1).

An interesting observation is that it is often difficult to predict how well PSL will be able to handle a specific situation. For example, starting position 6 was not passed during any demonstration, but PSL still managed to control the robot such that it reached the target in 7 out of 10 test runs. On the other hand, position 5 and 10 produced worse results than expected. Even though these starting positions were spatially close to several positions passed during the demonstrations, the directions at which the robot reached these positions were different, producing different laser scans, and PSL could consequently not find a suitable match. In some of the cases, inappropriate matches were found and the robot turned in the wrong direction.

In other cases, no match at all was found causing the robot to fall back on the reactive controller for a longer period and usually getting stuck in a corner.

The amount of training data used in this evaluation was fairly small. Only one demonstration from each starting position was performed. One reason why FPSL is able to solve the task despite the small amount of training is that all data potentially contribute to every action selection, independently of where in the demonstration it originally took place. Techniques that represent the whole behavior as a sequence with variations, typically require more training since information from the beginning of the demonstration does not contribute to action selection in other parts of the behavior. PSL does not relies on common features within a set of demonstrations and consequently does not require that demonstrations are compared or temporally aligned, see Section 1. In its current design, PSL is of course unable to perform a program-level imitation since it always rely on sensory-motor events, but it does not suffer from a large diversity in the demonstration set as long as the recent sensory-motor events bear necessary information to select a suitable action.

## 4.1 Conclusions and future work

In this chapter, we show that PSL can be used as a method for LfD, in a fairly realistic setting. The move from discrete state space used in previous work to the continuous state space appears to have a positive effect on generalization ability and prediction performance, especially on multi-dimensional data. The next step is to conduct experiments with the physical Kompai robot (Robosoft, 2010) in an attempt to verify the results in the real world. The fuzzy version of PSL proposed here, and specifically the introduction of context sets C, should be seen as one step towards integrating PSL in a hierarchical architecture. The higher level controller may be another instance of PSL working on a lower temporal resolution, or a completely different control system interacting with PSL by changing the responsibility \(\Lambda_t\) for each context (Equation 5). For an actual interaction to take place, PSL also has to feed information upwards, to higher level controllers. In previous work on behavior recognition (Billing et al., 2010), we have shown that PSL can be used to compute a bottom-up signal providing information about how well each context corresponds to present circumstances. While this has not been the focus of this chapter, we intend to evaluate these aspects of PSL in future work.

## 5. References

Alissandrakis, A., Nehaniv, C. L. & Dautenhahn, K. (2002). Imitation With ALICE: Learning to Imitate Corresponding Actions Across Dissimilar Embodiments, IEEE Transactions on Systems, Man and Cybernetics, Part A: Systems and Humans 32: 482–496.

Alissandrakis, A., Nehaniv, C. L., Dautenhahn, K. & Saunders, J. (2005). An Approach for Programming Robots by Demonstration: Generalization Across Different Initial Configurations of Manipulated Objects, Proceedings of 2005 International Symposium on Computational Intelligence in Robotics and Automation, Ieee, Espoo, Finland, pp. 61–66.

Argall, B. D., Chernova, S., Veloso, M. & Browning, B. (2009). A survey of robot learning from demonstration, Robotics & Autonomous Systems 57(5): 469–483.

Arkin, R. C. (1998). Behavior-Based Robotics, MIT Press.

Billard, A., Epars, Y., Cheng, G. & Schaal, S. (2003). Discovering imitation strategies through categorization of multi-dimensional data, Proceedings of the 2003 IEEE/RSJ Int. Conference on Intelligent Robots and Systems, Vol. 3, Las Vegas, Nevada, pp. 2998–3003 vol.3.

Billing, E. A. (2009). Cognition Reversed - Robot Learning from Demonstration, Lic. thesis, UmeÅ University. Department of Computing Science, UmeÅ, Sweden.

Billing, E. A. (2011). www.cognitionreversed.com.

Billing, E. A. & Hellström, T. (2010). A Formalism for Learning from Demonstration, Paladyn: Journal of Behavioral Robotics 1(1): 1–13.

Billing, E. A., Hellström, T. & Janlert, L. E. (2010). Behavior Recognition for Learning from Demonstration, Proceedings of IEEE International Conference on Robotics and Automation, Anchorage, Alaska.

Billing, E. A., Hellström, T. & Janlert, L. E. (2011). Predictive learning from demonstration, in J. Filipe, A. Fred & B. Sharp (eds), Agents and Artificial Intelligence, Springer Verlag, Berlin, pp. 186–200.

Brass, M., Bekkering, H., Wohlschläger, A. & Prinz, W. (2000). Compatibility between observed and executed finger movements: comparing symbolic, spatial, and imitative cues, Cognitive Psychology 44(2): 124–43.

Brooks, R. A. (1986). A Robust Layered Control System For A Mobile Robot, IEEE Journal of Robotics and Automation 2(1): 14–23.

Brooks, R. A. (1991). New Approaches to Robotics, Science 253(13): 1227–1232.

Byrne, R. W. & Russon, A. E. (1998). Learning by Imitation: a Hierarchical Approach, The Journal of Behavioral and Brain Sciences 16(3).

Calinon, S. (2009). Robot Programming by Demonstration - A Probabilistic Approach, EPFL Press.

Calinon, S., Guenter, F. & Billard, A. (2007). On Learning, Representing and Generalizing a Task in a Humanoid Robot, IEEE Transactions on Systems, Man and Cybernetics, Part B Special issue on robot learning by observation, demonstration and imitation 37(2): 286–298.

de Rengerval, A., D'halluin, F., Ardy, P., Gaussier, P. & Billard, A. (2010). A study of two complementary encoding strategies based on learning by demonstration for autonomous navigation task, Proceedings of the Tenth International Conference on Epigenetic Robotics, Lund, Sweden.

Demiris, J. & Hayes, G. (1997). Do robots ape?, Proceedings of the AAAI Fall Symposium on Socially Intelligent Agents, pp. 28–31.

Demiris, J. & Hayes, G. R. (2002). Imitation as a dual-route process featuring predictive and learning components: a biologically plausible computational model, MIT Press, pp. 327–361.

Demiris, Y. (1999). Movement Imitation Mechanisms in Robots and Humans, PhD thesis, University of Edinburgh.

Demiris, Y. & Johnson, M. (2003). Distributed, predictive perception of actions: a biologically inspired robotics architecture for imitation and learning. Connection Science 15(4): 231-243.

Fuller, R. (1995). Neural Fuzzy Systems, Abo Akademi University.

Gallese, V., Fadiga, L., Fogassi, L. & Rizzolatti, G. (1996). Action recognition in the premotor cortex, Brain 119(2): 593-609.

Haruno, M., Wolpert, D. M. & Kawato, M. M. (2001). MOSAIC Model for Sensorimotor Learning and Control, Neural Comput. 13(10): 2201-2220.

Klir, G. J. & Yuan, B. (1995). Fuzzy Sets and Fuzzy Logic: Theory and Applications, Prentice Hall.

Matić, M. (1997). Behavior-Based Control: Examples from Navigation, Learning, and Group Behavior, Journal of Experimental and Theoretical Artificial Intelligence 9(2-3): 323-336.

Matić, M. J. (2002). Sensory-motor primitives as a basis for imitation: linking perception to action and biology to robotics, MIT Press, pp. 391-422.

Matić, M. J. & Marjanović, M. J. (1993). Synthesizing Complex Behaviors by Composing Simple Primitives, Proceedings of the European Conference on Artificial Life, Vol. 2, Brussels, Belgium, pp. 698-707.

Microsoft (2011). Microsoft Robotics Developer Studio. URL: http://msdn.microsoft.com/en-us/robotics/

Myers, B. C. & Rabiner, L. R. (1981). A Comparative Study of Several Dynamic Time-Warping, The Bell System Technical Journal 60(7): 1389-1409.

Nehaniv, C. L. & Dautenhahn, K. (2000). Of hummingbirds and helicopters: An algebraic framework for interdisciplinary studies of imitation and its applications, Vol. 24, World Scientific Press, pp. 136-161.

Nehaniv, C. L. & Dautenhahn, K. (2001). Like Me? - Measures of Correspondence and Imitation, Cybernetics and Systems 32: 11-51.

Nicolescu, M. (2003). A Framework for Learning from Demonstration, Generalization and Practice in Human-Robot Domains, PhD thesis, University of Southern California.

Rizzolatti, G., Camarda, R., Fogassi, L., Gentilucci, M., Luppino, G. & Matelli, M. (1988). Functional organization of inferior area 6 in the macaque monkey. II Area F5 and the control of distal movements., Experimental brain research. Experimentelle Hirnforschung. Experimentation cerebrale 71(3): 491-507.

Rizzolatti, G. & Craighero, L. (2004). The Mirror-Neuron System, Annual Review of Neuroscience 27: 169-192.

Robosoft (2010). www.robosoft.com.

Robosoft (2011). Kompai Robot.

Rohrer, B. (2007). S-Learning: A Biomimetic Algorithm for Learning, Memory, and Control in Reaching Tasks, IEEE Coast, Hawaii, pp. 148 - 151.

Rohrer, B. & Hogan, N. (2006). BECCA - A Brain Emulating Cognition and Control Architecture, Technical report, Cybernetic Systems Integration Department, University of Sandia National Laboratories, Albuquerque, NM, USA.

Tani, J. I. & Sugita, Y. (2004). Self-Organization of Distributedly Represented Multiple Behavior Schemata in a Mirror System : Reviews of Robot Experiments Using RNNPB, Neural Networks 17: 1273-1289.

Wolpert, D. M. & Kawato, M. (1998). Multiple paired forward and inverse models for motor control.
