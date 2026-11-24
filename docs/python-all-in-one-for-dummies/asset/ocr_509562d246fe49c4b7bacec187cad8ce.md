ROS uses a publish-subscribe system, similar to a newspaper. A newspaper publishes stories, but only the people who subscribe to the newspaper see those stories. A subscriber might want a subscription only to the comics or the front page. A robot like ours might publish the current value of the ultrasonic sensor or the current camera image (or even a video stream) and other computers or robots on the network could subscribe to the video stream and see what your robot is seeing. And your robot could subscribe to other sensors (such as a temperature sensor in the middle of the room) or even look at what other robots are seeing.

The power of this technique is that now you can make your robot part of an ecosystem consisting of computers, sensors, and even people making use of your data and contributing information to your robot.

We could build a ROS interface on our robot and then control it remotely and feed sensor data to other computers. To give you an idea of the scalability of this software, you could control the robot car as well as a giant industrial robot and even coordinate the two robots to work together.

In many ways, ROS (and now ROS2) rocks. Find out more about ROS at https://www.ros.org. John Shovic is standing with his giant, industrial, ROS-controlled robot in the picture in this sidebar. For a holiday-themed example of the big robot in motion, check out this YouTube video: https://youtu.be/uLSKEzh7Eps. John is not in the picture but helped with the ROS code to make the robot dance.

![](bbox=[0.39, 0.55, 0.71, 0.89])