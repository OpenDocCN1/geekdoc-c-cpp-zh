
provide enough space behind a food container; therefore, the grab-arm should be located on the left-hand side of a food container.

![](img/0d4685a922a097ef5678003d775e0a5f_60_0.png)

![](img/0d4685a922a097ef5678003d775e0a5f_60_1.png)

![](img/0d4685a922a097ef5678003d775e0a5f_60_2.png)

Fig. 9. The design of a novel feeding robot for Korean food. A spoon-arm (lower left-hand-side figure) for transferring food and a grab-arm (lower right-hand-side figure) for picking up and releasing food

The spoon-arm has two additional variables, namely the motorized prismatic motion toward a user's mouth, and the manual change of the link length between the first axis and the second axis of the grab-arm. Fig. 11 shows the overall workspace of a grab-arm. In accordance with the position of a user's mouth, the predefined location in front of the mouth is adjusted when the system is installed. The height of the spoon on the spoon-arm is 250-381 mm with respect to the surface of a table. The height of the spoon-arm depends on the table height. We assume that the height of a table is 730-750 mm. The spoon could be located at a height of 980-1131 mm with respect to the ground. According to the statistics of the Korean disabled, the height of a user's mouth could be 1018 mm (female) and 1087 mm (male), as shown in Table 1. Thus, the height of the spoon corresponds with the height of the user's mouth.

| Item | Sitting height on a wheelchair | The distance from a crown to a mouth | Mouth height on a wheelchair |
|---|---|---|---|
| Male | 1261 | 174 | 1087 |
| Female | 1187 | 169 | 1018 |

Table 1. Statistics of wheelchair users (unit: mm)

![](img/0d4685a922a097ef5678003d775e0a5f_61_0.png)

Fig. 10. The configuration of a grab-arm

![](img/0d4685a922a097ef5678003d775e0a5f_61_1.png)

Fig. 11. The work space of a spoon-arm

## 3. Basic operation of the self-feeding robot

We built two arm configurations of the developed self-feeding robot: a dual-arm configuration and a single-arm configuration. A dual-arm configuration follows an original design concept using both a spoon-arm and a grab-arm. A single-arm configuration uses only the spoon-arm, and a caregiver takes the role of the grab-arm. We explain the two arm configurations of the feeding robot in the following sections.

### 3.1 Dual-arm configuration

A dual-arm robotic system is applied in accordance with an original design concept. If a caregiver prepares food, users can eat the food on the basis of their intentions. A grab-arm picks up the desired food on a food container, and the arm releases the food on the spoon of a spoon-arm. The spoon-arm moves the spoon to the user’s mouth. Then the user can eat the food on the spoon.

![](img/0d4685a922a097ef5678003d775e0a5f_62_0.png)

Fig. 12. The sequential motions of the self-feeding robot in dual-arm configuration. From the top left-hand side, the robot puts a gripper into a bowl of water and then grasps rice

The self-feeding robots have three operation modes: an automatic mode, a semiautomatic mode, and a manual mode. The automatic mode has a fixed serving sequence of dishes; users only push a start button when they want to eat the next food on a spoon. In a semiautomatic mode, a user can choose the dishes on the basis of their intention. In this mode, a user can have the dishes that they want to eat. In a manual mode, the user can choose food and control the posture of the robot. In all three modes, the user can select the feeding timing when they want eat.

In experiments on handling boiled rice, we observed that releasing rice is as important as picking up rice. The stickiness of the boiled rice can change depending on its temperature. Slightly cool rice is difficult to release from the gripper. In order to solve this problem, the feeding robot automatically puts the gripper of the grab-arm in water before grasping the food. The water is located in a bowl next to the rice. When this is done, the gripper can release the rice on the spoon because of the stickiness of the rice has decreased. Fig. 12 shows the whole operation of the self-feeding robot.

The amount of rice picked up is adjusted on the basis of actual experiments on rice grasping. A gripper’s mechanism is the simple opening/closing of gripper fingers via a linear actuator. The weight of the rice corresponding to one grasping motion increases depending on the open/close width (Fig. 13) of the fingers of the gripper when grasping begins, as shown in Fig. 13. The default open/close width of the gripper is 32 mm in order to grasp an average of 10 g rice. The close width of the gripper makes the grasping force to food. Thus, we can grasp various foods by adjusting the open/close width of the gripper.

![](img/0d4685a922a097ef5678003d775e0a5f_63_0.png)

![](img/0d4685a922a097ef5678003d775e0a5f_63_1.png)

Fig. 13. Amount of rice in a single grasp

### 3.2 Single-arm configuration

A spoon-arm could be used independently without a grab-arm, as shown in Fig. 14. The caregiver manually picks up the food on a tray and puts the food on the spoon of a spoon-arm. The next step is similar to that of the dual-arm robotic arm. A caregiver only provides a user with food when the spoon is empty in the home position. From the perspective of a caregiver, he or she can reduce the amount of time needed to check or wait while the user is chewing. From the perspective of the user, the food can be eaten when he or she wants to eat. Although a user may have difficulty choosing food in an automatic manner, he or she can chew the food sufficiently without considering the next spoon serving from a caregiver. From an economical point of view, the single-arm configuration has a lower cost in comparison with the dual-arm configuration. Applying a spoon-arm has advantages in facilities such as hospitals or nursing homes. One caregiver supports more than one consumer. That means one caregiver can serve food on the spoons of multiple users' spoon-arms in turn. This configuration is especially useful if the labor cost of a caregiver is not high, as in developing countries.

## 4. User test

At first, we designed the self-feeding robot on the basis of users' opinions in order to develop a practical system. After constructing the prototype of the self-feeding robot, we performed a user test using seven people with disabilities via the developed self-feeding robot. Participants used the self-feeding robot to eat Korean food, and we collected feedback.

### 4.1 Users' overall feedback on the self-feeding robot

In the users' opinions, a self-feeding robot could be useful when a user stays at home alone. The self-feeding robot can be used in two situations: one is solitary eating and the other is eating together. The most important role is in supporting self-feeding without a caregiver when people with disabilities stay in their homes alone and caregivers prepare the food in advance.

Some users prefer using a large spoon. For example, a spoon could be a Chinese-style spoon. If a spoon is large, then it can be used to feed wet food. However, a female user could prefer to use a small-sized spoon. The size of the spoon should be customized according to the user preferences. We will consider several spoons with various sizes as well as various depths. Users sometimes request quick motion of the robotic arm. A user wants to be able to adjust the motion speed of the self-feeding robot. The adjusting speed should be customized to the user.

The spoon should tilt to the user's mouth in order to unload the food on a spoon easily when the spoon arm is positioned in the user's mouth. Technically, the spoon should tilt to a user with cerebral palsy because such a user can move his/her head to a limited extent. If the self-feeding robot does not have a tilting function, then the user will struggle to eat the food on the spoon. Specifically, if the robot has a range detection sensor around the spoon, then the robot could move more intelligently in front of the user's mouth. That means a spoon automatically tilts in front of a user's mouth. If a user's mouth moves, the preprogrammed motion is not suitable. If a spoon tilts in the wrong position, food could drop down on the floor. Some people with cerebral palsy or muscular disease have trouble moving their neck, and thus the tilting function of a spoon should be an option.

Users and experts want to eat food comfortably using a spoon. For instance, the proposed system moves the spoon in front of the user's face. At that time, the spoon moves to the user's mouth along the sagittal plane, as shown in Figs. 15 (a) and (b). Some users complain
