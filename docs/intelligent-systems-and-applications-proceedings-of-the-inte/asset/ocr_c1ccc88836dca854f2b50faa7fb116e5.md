Imagination of movement changes the sensorimotor rhythms (SMR) which refer to oscillations in brain activity recorded form somatosensory and motor areas. Brain oscillations are typically categorized according to specific frequency bands which are called by Greek letters (delta: <4Hz, theta: 4-7Hz, alpha : 8-12Hz, beta : 12-30Hz, gamma : >30Hz).Alpha activity recorded from sensorimotor area is also called mu activity. The frequency bands that are most important for motor imagery are mu and beta in EEG signals.

The merits of a BCI device include the real-time measurement and process of brain signals to detect certain patterns that reflect the user's intent. This signal processing mechanism involves three stages: preprocessing, feature extraction and detection and classification. Preprocessing aims at simplifying subsequent processing operations without losing relevant information. The feature extraction algorithms of a BCI calculate features of sensorimotor rhythms. Feature extraction can be seen as another step in preparing the signals to facilitate the subsequent and last signal processing stage that is detection and classification. In the detection and classification part, after the user elicits certain brain patterns by performing mental tasks according to mental strategies, the BCI detects and classifies these patterns and translates them into appropriate commands for BCI processing.

# 2. Materials and Methods

In this section we will introduce our adaptive algorithm which can reach 85% accuracy and reduce online training time to 2 minutes. All EEG data in this paper were recorded from a portable device : Mindo 4S with a 4-channels spring loaded dry sensor. The sample rate is 512Hz, which is then down-sampled to 100Hz.

As shown in Fig. 1, when the user is executing the task, we record the ongoing EEG data as Personal New Source Data from the user by Mindo-4S, and process these data through LDA Ensemble System, which is our principle algorithm architecture. Finally, the final probability manner help us determine the user's intent. During the processing, the Personal New Source Data will be added into both Prior Tuned Architecture and Personalized Architecture to be filtered, extracted features and classified.

# 2.1 Prior Tuned Architecture

The Prior Tuned Architecture consists of a set of Prior Tuned Data which is previously recorded in our laboratory from 7 right-handed subjects which consist of 5 male and 2 female. When the user is executing the task, the Personal New Source Data will be added into Prior Tuned Data and join the filtering, CSP, and LDA.

# 2.2 Personalized Architecture

Personalized architecture consists of the 2 minutes online training data of a certain user. Just like what we do in Prior Tuned Architecture, after the Personal New Source Data is added to training data, we filter all the data, use CSP and LDA algorithm to extract feature and classify.