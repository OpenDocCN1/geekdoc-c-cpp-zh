
Mechanism Design, Cluj-Napoca, România, Springer Berlin / Heidelberg, 2010, pp. 557-565, ISBN 978-90-481-9688-3.

Schmitt, J., Stecher, C., Raatz, A., Hesselbach, J., Vietor, T., Franke, H.-J. (2009). Reconfigurable Parallel Kinematic Structures for Spreading Requirements. In: Proc. of the 14th IASTED International Conference on Robotics and Applications (RA 2009), Cambridge.

Setchi, R-M & Lagos, N. (2004). Reconfigurability and Reconfigurable Manufacturing Systems – State-of-the-art Review. In: Proc. 2nd. IEEE International Conference on Industrial Informatics (INDIN). Berlin.

Stecher, C. (2010). Modellierung komplexer Anforderungen. Ph.D. Thesis, TU Braunschweig, Verlag Dr. Hut, München. ISBN 978-3-86853-545-7.

Stecher, C., Franke, H.-J. (2009). Requirements Models for Collaborative Product Development. In: Proc. of the 19th CIRP Design Conference, Cranfield, pp. 24-31.

Stecher, C., Franke, H.-J. (2009). Managing Requirements as the Core of Multi-Disciplinary Product Development. CIRP Journal of Manufacturing Science and Technology, Vol. 1, Iss. 3, pp. 153-158.

Stecher, C., Pavlović, N., Franke, H.-J. (2007). Parallel Robots with Adaptronic Components – Design Through Different Knowledge Domains. In: Proc. of 12th IFToMM World Congress, Besançon, France, 2007.

Steiner, R. (1998). Systems Architectures and evolvability - definitions and perspectives. In: Proc. of the 8th Annu Symp. INCOSE, Vancouver, 1998.

Steiner, R. (1999). Enduring Systems Architectures. In: Proc. of the 10th Int. Symp. INCOSE, Brighton, 1999.

Theing, C., LM; Angeles, J.; Chuan, Li. (2007). Management of Parallel-Manipulator Singularities Using Joint-Coupling. In: Advanced Robotics, Vol. 21, No. 5-6, pp. 583-600.

Weilkiens, T. (2008). Systems Engineering with SysML/UML - Modeling, Analysis, Design. Morgan Kaufmann. ISBN-9780123724742.

Wenger, Ph., Chahlaoui, D. (1998). Workspace and Assembly Modes in Fully-Parallel Manipulators: A Descriptive Study. In: Proc. of the International Conference on Advances in Robotic Kinematics. Salzburg, 1998, pp. 117-126.

Woell, S., Shea, K. (2009). A Computational Product Model for Conceptual Design Using SysML. In: Proc. of the ASME 2009 International Design Engineering Technical Conferences & Computers and Information in Engineering Conference IDETC/CIE 2009, San Diego.

Wurst, K.-H. & Petzing, U. (2002). PKM Concept for Reconfigurable Machine Tools. Proc. of the 4th Chemnitz Parallel Kinematic Seminar, Chemnitz, 2002, pp. 683-696.

Yang, G., Chen, I-M., Lim, W.K., Yeo, S.H. (2001). Kinematic Design of Modular Reconfigurable In-Parallel Robots. In: Autonomous Robotics No. 10, 2001, pp. 83-89.

Yim, M., et al. (2007). Modular Self-Reconfigurable Robot Systems - Challenges and Opportunities for the Future. In: IEEE Robotics and Automation Magazine, March 2007, pp. 43-52.

Yim, M.; Duff, D.G.; Roufas, K.D. (2000). "PolyBot: a modular reconfigurable robot," Robotics and Automation, 2000. In: Proc. of ICRA '00, pp. 514-520.

## Part 3

### Vision and Sensors

## Real-Time Robotic Hand Control Using Hand Gestures

Jagdish Lal Raheja, Radhey Shyam, G. Arun Rajshekar and P. Bhanu Prasad

Digital Systems Group, Central Electronics Engineering Research Institute (CEERI)/Council of Scientific & Industrial Research (CSIR), Pilani, Rajasthan India

### 1. Introduction

Interpretation of human gestures by a computer is used for human-machine interaction in the area of computer vision [3][28]. The main purpose of gesture recognition research is to identify a particular human gesture and convey information to the user pertaining to individual gesture. From the corpus of gestures, specific gesture of interest can be identified[30][36], and on the basis of that, specific command for execution of action can be given to robotic system[31]. Overall aim is to make the computer understand human body language [14], thereby bridging the gap between machine and human. Hand gesture recognition can be used to enhance human-computer interaction without depending on traditional input devices such as keyboard and mouse. Hand gestures are extensively used for telerobotic control applications [20]. Robotic systems can be controlled naturally and intuitively with such telerobotic communication [38] [41]. A prominent benefit of such a system is that it presents a natural way to send geometrical information to the robot such as: left, right, etc. Robotic hand can be controlled remotely by hand gestures. Research is being carried out in this area for a long time. Several approaches have been developed for sensing hand movements and controlling robotic hand [9][13][22]. Glove technique is a well-known means of recognizing hand gestures. It utilizes sensor attached mechanical glove devices that directly measure hand and/or arm joint angles and spatial position. Although glove-based gestural interfaces give more precision, it limits freedom as it requires users to wear cumbersome patch of devices. Jae-Ho Shin et al [14] used entropy analysis to extract hand region in complex background for hand gesture recognition system. Robot controlling is done by fusion of hand positioning and arm gestures [2][32] using data gloves. Although it gives more precision, it limits freedom due to necessity of wearing gloves. For capturing hand gestures correctly, proper light and camera angles are required. A technique to manage light source and view angles, in an efficient way for capturing hand gestures, is given in [26]. Reviews have been written on the subsets of hand postures and gesture recognition in [6] and [18]. The problem of visual hand recognition and tracking is quite challenging. Many early approaches used position markers or colored bands to make the problem of hand recognition easier, but due to their inconvenience, they cannot be considered as a natural interface for the robot control [24]. A 3D Matlab Kinematic model of a PUMA [1][4][16] robot is used for executing actions by hand gesture[39]. It can be extended to any robotic system with a number of specific commands suitable to that system [17].

In this chapter, we have proposed a fast as well as automatic hand gesture detection and recognition system. Once a hand gesture is recognised, an appropriate command is sent to a robot. Once robot receives a command, it does a pre-defined work and keeps doing until a new command arrives. A flowchart for overall controlling of a robot is given in figure 1.

![](img/0d4685a922a097ef5678003d775e0a5f_423_0.png)

Fig. 1. Flow diagram for robot control using hand gestures

### 2. Methodology

The proposed methodology involves acquisition of live video from a camera for gesture identification. It acquires frames from live video stream in some given time interval[15]. In this case frame capture rate for gesture search is 3 frames per second. The overall proposed technique to acquire hand gestures and to control robotic system using hand gestures is divided into four subparts:

- Image acquisition to get hand gestures.
- Extracting hand gesture area from captured frame.
- Determining gesture by pattern matching using PCA algorithm.
- Generation of instructions corresponding to matched gesture, for specified robotic action.

### 2.1 Image acquisition to get hand gestures

First step is to capture the image from video stream. It is assumed that while capturing video, black background with proper light source is used. To minimize number of light sources, arrangement of the light sources and camera is made as shown in figure 2.

![](img/0d4685a922a097ef5678003d775e0a5f_424_0.png)

Fig. 2. Arrangement of light sources for image acquisition

From video stream one frame is captured every 1/3 of a second. Our aim is to identify the frame that contains hand gesture shown by human. For this we are searching the frame in which there is no or least movement. Required frame is identified by comparing three continuously captured frames. Motion parameter is determined for each frame by counting total pixels of mismatching. If motion parameter is less than the specified threshold value, it is considered as a frame having least movement of object i.e. the head of the person. Analysis of frames to find the frame of interest is carried out by converting the captured frame into a binary frame[23]. Since binary images have values of one or zero, differences of white pixels between newly captured frame and two previously captured frames are determined and they are added together to find motion parameter. XOR function is used to find the differences in white pixels [5][15]. If frame1, frame2, and frame3 are three matrices containing three frames captured in three continuous time slots respectively then:

```
fr1 = frame1 XOR frame3
```

```
fr2 = frame2 XOR frame3
```
