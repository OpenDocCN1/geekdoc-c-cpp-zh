# Heartbeat measurement based on laser speckle fingerprint

Kahlil Muchtar, Chia-Hung Yeh, Cheng-Wei Lee, Wen-Hung Xu, Po-Yi Sung and Chia-Chen Kuo

1Department of Electrical Engineering National Sun Yat-sen University, Kaohsiung, Taiwan 2 Chung-Shan Institute of Science and Technology, Taoyuan, Taiwan 3 National Center of High-performance Computing, under the National Applied Research Laboratories, Hsinchu, Taiwan

D023010006@student.nsysu.edu.tw yeh@mail.ee.nsysu.edu.tw

Abstract. Traditional human pulse detection usually needs to surround the arm or take pressure on human body, but it is inconvenient for injured patients. The main goal of this paper is to measure the human heartbeat without any pressure. A laser speckle fingerprint recognition system has been proposed for hum an heartbeat measurement. The proposed system pre-processes the laser speckle image with Butterworth filter to enhance the quality and edge of the fingerprint, and calculates the relations between a set of images with 2D correlation method in order to predict the pulse rate. According to the experiments, the proposed system achievesa high-accuracy of the pulse rate measurement and could assist in observing the human heartbeat effectively.

Keywords: Laser speckle, fingerprint, pattern recognition, image processing, heartbeat.

# 1 Introduction

Biometric feature has become a popular topic for research since human notice that the biometric feature can represent distinct persons accurately. Biometric features involve fingerprint, iris, DNA, finger palm, lips, palm vein pattern and voice. These biometric features are unique and hard to counterfeit, so they are popular in individual authentication researches. Biometric verification systems [1, 2], however, have some disadvantages. For instance, various data are required to store biometric features may also change from time to time, resulting in the inaccuracy of identification. Of all the biometric verification methods, optical technology-based verification is the one that have received a great deal of attention. This verification systems can provide a high level of security, and have the following practical advantages [3]. Optical identification system is contact-free, and avoids pressing human body. Simple and inexpensive devices are enough for the optical identification systems, and could be miniaturized to create feasible solutions easily.