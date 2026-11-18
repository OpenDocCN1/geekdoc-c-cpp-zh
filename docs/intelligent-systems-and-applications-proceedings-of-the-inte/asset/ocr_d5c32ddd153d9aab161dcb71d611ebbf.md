# ## 2. Related researches

In gesture recognition techniques, there are two main streams. One is using the sensors and some kinds of hardware to construct the gesture capturing mechanism [4, 5, 6, 7, 8]. Most of them apply some special sensor-based tools to retrieve the information of hand motions, for example, sensing glove [4, 5], magic wand [6], touch-screen personal device [7] and mobile phone [8]. They are not natural ways to control the devices. Especially, the sensor-based mechanical tools could be expensive and awkward.

Conversely, the other one is the vision-based technique which offers more natural interaction without using wearable devices in the hands and more user-friendly functions which are important in human-computer interaction (HCI) [9]. The vision-based hand gesture provides several notable advantages including that it is non-intrusive and inexpensive. Thus, vision-based approach is more intuitive than sensor-based one in hand gesture recognition.

The remainder of this paper is organized as the followings: Section III introduces the methodology of the proposed system. Section IV provides the experiment results. The final section is the conclusion.

![](bbox=[0.25, 0.42, 0.75, 0.6])

Fig. 1. The flow chart of the system

# ## 3. System Design

# ### 3.1 The system description

In this proposed vision-based virtual keyboard system, there are two components. They are the paper panel and the finger gesture recognition system. The flow chart of the system is demonstrated in Fig. 1. To input a key into devices, a user can only just use a finger to point an English letter position on the panel. Initially, the system detects the region of interesting (ROI) of the paper panel (virtual keyboard) and calibrates the