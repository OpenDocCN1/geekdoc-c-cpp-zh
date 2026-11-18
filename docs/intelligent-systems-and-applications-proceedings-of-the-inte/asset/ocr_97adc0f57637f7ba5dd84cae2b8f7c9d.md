$$Cb' = \frac{1}{N} \sum_{k=1}^{N} \sum_{i=1}^{N} (x,y) e_{Ps_k} W_{(Cb_n, Cr_n)} \times CB_{(x,y)}$$ $$Cr' = \frac{1}{N} \sum_{k=1}^{N} \sum_{i=1}^{N} (x,y) e_{Ps_k} W_{(Cb_n, Cr_n)} \times CR_{(x,y)}$$ (3)

, where N is the total frame number, (x,y) is the pixel location, Ps_k is the skin color set of kth frame and W_(Cb_n, Cr_n) is the weighting value of (Cb_n, Cr_n) bin.

# 3.5 Fingertip detection

After completing the skin detection, the system has to define the position of the fingertip. In order to calculate the position of the fingertip, the system needs to obtain more complete information about skin color and the edge of the finger. To find the fingertip point on the edge point, all of the Euclidean distances between the gravity center point and every hand edge point are calculated. The point with the farthest from the hand center will be the fingertip point.

# 3.6 Recognizing the pressed button

According to the fingertip point, the system will obtain the position of corresponding letter key. To make sure if a user is pointing (pressing) a letter key, the system adds a mechanism for avoiding output a letter randomly. That is, the user's fingertip has to point (press) on the letter key over one second (30 continuous frames), and then the system make sure that the user are selecting that key.

# 4. Experiment

The proposed system is implemented by Dev-C++/GNU C++ with OpenCV 2.1 and is run on the Intel Core i5 processor's computer based on 64-bit version of Windows 7 operating system. The webcam is Microsoft HD5000 and the resolution of video is 640x480.

# 4.1 System Operation

Based on the descriptions of research methods in the previous section, the experimental operation consists of capturing region of interest (ROI) of the panel, aligning the image of the panel, detecting and learning the skin color, detecting the fingertip and determining the position, sending out the pressed letter, etc. The procedures of operation are as follows:

+   Step 1. Capturing the region of interest (ROI) of the panel – Firstly, the system detects the green pixel on the panel. The total number of pixels is counted to see if it is larger than the threshold value.

+   Step 2. Aligning the image of the panel – If the green pixels are over the threshold, the system will detect the red dot, find out the red section from inside and locate the center of each red area. Then, the system can get the four corners for calibration. By using perspective transform, the system will adjust the skew panel to the normal one.