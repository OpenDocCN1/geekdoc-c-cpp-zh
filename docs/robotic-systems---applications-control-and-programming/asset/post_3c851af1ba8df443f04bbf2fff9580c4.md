
- [16] Katupitiya, J., Radajewski, R., Sanderson, J., Tordon, M. Implementation of PC Based Controller for a PUMA Robot. Proc. 4th IEEE Conf. on Mechatronics and Machine Vision in Practice. Australia, p.14-19. (doi:10.1109/MMVP.1997.625229), 1997.
- [17] R. Kjeldsen, J. Kinder. Visual hand gesture recognition for window system control, in International Workshop on Automatic Face and Gesture Recognition (IWAFGR), Zurich: pp. 184-188, 1995.
- [18] Mohammad, Y.; Nishida, T.; Okada, S.; Unsupervised simultaneous learning of gestures, actions and their associations for Human-Robot Interaction, Intelligent Robots and Systems, 2009. IROS 2009. IEEE/RSJ International Conference on, vol., no. pp.2537-2544, 10-15 Oct. 2009.
- [19] Moezzi and R. Jain, "ROBOGEST: Telepresence Using Hand Gestures". Technical report VCL-94-104, University of California, San Diego, 1994.
- [20] M. Moore, A DSP-based real time image processing system. In the Proceedings of the 6th International Conference on signal processing applications and technology, Boston MA, August 1995.
- [21] Nolker, C.; Ritter, H.; Parametrized SOMs for hand posture reconstruction, Neural Networks, 2000. IJCNN 2000, Proceedings of the IEEE-INNS-ENNS International Joint Conference on, vol.4, no., pp.139-144 vol.4, 2000
- [22] Nolker C., Ritter H., Visual Recognition of Continuous Hand Postures, IEEE Transactions on neural networks, Vol 13, No. 4 July 2002, pp. 983-994.
- [23] O. Kaya, Y. Sato and H. Koike. Real-Time Fingertip Tracking and Gesture Recognition. IEEE Computer Graphics and Applications: 64-71, 2002.
- [24] Ozer, I. B., Lu, T., Wolf, W. Design of a Real-Time Gesture Recognition System: High Performance through algorithms and software. IEEE Signal Processing Magazine. pp. 57-64, 2005.
- [25] V.I. Pavlovic, R. Sharma, T.S. Huang, Visual interpretation of hand gestures for human-computer interaction: A Review, IEEE Transactions on Pattern Analysis and Machine Intelligence 19(7): 677-695, 1997.
- [26] Quek, F. K. H., Mysliwiec, T., Zhao, M. (1995). Finger Mouse: A Free hand Pointing Computer Interface. Proceedings of International Workshop on Automatic Face and Gesture Recognition, pp.372-377, Zurich, Switzerland.
- [27] A.K. Ratha, N.K. Jain, FPGA-based computing in computer vision, Computer Architecture for Machine Perception, CAMP ’97. Proceedings Fourth IEEE International Workshop on. pp. 128-137, 20-22 Oct 1997.
- [28] Ramamoorthy, N. Vaswani, S. Chaudhury, S. Banerjee, Recognition of Dynamic hand gestures, Pattern Recognition 36: 2069-2081, 2003.
- [29] Sawah A.E., et al., a framework for 3D hand tracking and gesture recognition using elements of genetic programming. 4th Canadian conference on Computer and robot vision, Montreal, Canada, 28-30 May, 2007, pp. 495-502.
- [30] Sergios Theodoridis, Konstantinos Koutroumbas, Pattern Recognition, Elsevier Publication, Second Edition, 2003.
- [31] Seyed Eghbal Ghobadi, Omar Edmund Loeppprich, Farid Ahmadov Jens Bernshausen, Real Time Hand Based Robot Control Using Multimodal Images, IAENG International Journal of Computer Science, 35:4, IJCS_35_4_08, Nov 2008.
- [32] Shin M. C., Tsap L. V., and Goldgof D. B., Gesture recognition using bezier curves for visualization navigation from registered 3-d data, Pattern Recognition, Vol. 37, Issue 5, May 2004, pp.1011-1024.
- [33] N Shirazi and J. Ballagh, "Put Hardware in the Loop with Xilinx System Generator for DSP", Xcell Journal online, May 2003, http://www.xilinx.com/publications/xcellonline/xcell/47/xc_svsen47.htm
- [34] Stephen D. Brown, R.J. Francis, J.Rose, Z.G.Vranesic, Field Programmable Gate Arrays, 1992.
- [35] Starner T., Pentland. A., Real-time American Sign Language recognition from video using hidden markov models. In SCV95, pages 265–270, Ames Street, Cambridge, 1995.
- [36] Triesch J., Malsburg. C.V.D., Robotic gesture recognition. In Gesture Workshop, pages 233–244, Nara, Japan. 1997.
- [37] Tomita, A., Ishii. R. J. Hand shape extraction from a sequence of digitized grayscale images. Proceedings of twentieth International Conference on Industrial Electronics, Control and Instrumentation, IECON ’94, vol.3, pp.1925–1930, Bologna, Italy, 1994.
- [38] Verma R., Dev A., Vision based Hand Gesture Recognition Using finite State Machines and Fuzzy Logic, International Conference on Ultra-Modern Telecommunications & Workshops, 12-14 Oct, 2009, pp. 1-6, in St. Petersburg, Russia.
- [39] Walla Walla University, robotic lab PUMA 762. http://www.mathworks.com/matlabcentral/fileexchange/14932
- [40] Xilinx Inc. System Generator for DSP, Users Guide http://www.sssw.xilinx.com/l/products/softwa-e/svstzen/docps/userl.guide.htm
- [41] Ying Wu, Thomas S Huang, Vision based Gesture Recognition: A Review, Lecture Notes In Computer Science; Vol. 1739, Proceedings of the International Gesture Workshop on Gesture-Based Communication in Human-Computer Interaction, 1999.

## Robotics Arm Visual Servo: Estimation of Arm-Space Kinematics Relations with Epipolar Geometry

Ebrahim Mattar
Intelligent Control & Robotics, Department of Electrical and Electronics Engineering,
University of Bahrain
Kingdom of Bahrain

### 1. Introduction

### 1.1 Visual servoing for robotics applications

Numerous advances in robotics have been inspired by reliable concepts of biological systems. Necessity for improvements has been recognized due to lack of sensory capabilities in robotic systems which make them unable to cope with challenges such as anonymous and changing workspace, undefined location, calibration errors, and different alternating concepts. Visual servoing aims to control a robotic system through artificial vision, in a way as to manipulate an environment, in a similar way to humans actions. It has always been found that, it is not a straightforward task to combine “Visual Information” with a “Arm Dynamic” controllers. This is due to different natures of descriptions which defines “Physical Parameters” within an arm controller loop. Studies have also revealed an option of using a trainable system for learning some complicated kinematics relating object features to robotics arm joint space. To achieve visual tracking, visual servoing and control, for accurate manipulation objectives without losing it from a robotics system, it is essential to relate a number of an object’s geometrical features (object space) into a robotics system joint space (arm joint space). An object visual data, and play important role in such sense. Most robotics visual servo systems rely on object “features Jacobian”, in addition to its inverse Jacobian. Object visual features inverse Jacobian is not easily put together and computed, hence to use such relation in a visual loops. A neural system have been used to approximate such relations, hence avoiding computing object’s feature inverse Jacobian, even at singular Jacobian postures. Within this chapter, we shall be discussing and presenting an integration approach that combines “Visual Feedback” sensory data with a “6-DOF robotics Arm Controller”. Visual servo is considered as a methodology to control movements of a robotics system using certain visual information to achieve a task. Visual data is acquired from a camera that is mounted directly on a robot manipulator or on a mobile robot, in which case, motion of the robot induces camera motion. Differently, the camera can be fixed, so that it can observe the robot motion. In this sense, visual servo control relies on techniques from image processing, computer vision control theory, kinematics, dynamic and real time computing.

Robotics visual servoing has been recently introduced by robotics, AI and control communities. This is due to the significant number of advantages over blind robotic systems. Researchers have also demonstrated that, VISUAL SERVOING is an effective and a robust framework to control robotic systems while relying on visual information as feedback. An image-based scheme task is said to be completely performed if a desired image is acquired by a robotic system. Numerous advances in robotics have been inspired by the biological systems. In reference to Fig. (1), visual servoing aims to control a robotics system through an artificial vision in a way as to manipulate an environment, comparable to humans actions. Intelligence-based visual control has also been introduced by research community as a way to supply robotics system even with more cognitive capabilities. A number of research on the field of intelligent visual robotics arm control have been introduced. Visual servoing has been classified as using visual data within a control loop, enabling visual-motor (hand-eye) coordination. There have been different structures of visual servo systems. However, the main two classes are: Position-Based Visual Servo systems (PBVS), and the Image-Based Visual Servo systems (IBVS). In this chapter, we shall concentrate on the second class, which is the Image-based visual servo systems.

![](img/0d4685a922a097ef5678003d775e0a5f_439_0.png)

### Fig. 1. Overall structure of an ANN based visual servoing
