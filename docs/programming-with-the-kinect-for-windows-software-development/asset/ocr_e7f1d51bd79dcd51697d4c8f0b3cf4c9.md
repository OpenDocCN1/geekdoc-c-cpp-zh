# A bit of background

The development of a motion-sensing input device by Microsoft was first announced under the code name Project Natal on June 1, 2009, at the E3 2009. Kinect was launched in November 2010 and quickly became the fastest selling consumer electronics device according to Guinness World Records.

On June 16, 2011, Microsoft announced the release of the Kinect for Windows Software Development Kit (SDK). Early in 2012, Microsoft shipped the commercial version of the SDK, allowing developers all around the world to use the power of the Kinect sensor in their own applications. A few months later, in June 2012, Microsoft shipped Kinect SDK 1.5, and that version is used in this book.

# The sensor

Think of the Kinect sensor as a 3D camera—that is, it captures a stream of colored pixels with data about the depth of each pixel. It also contains a microphone array that allows you to capture positioned sounds. The Kinect sensor’s ability to record 3D information is amazing, but as you will discover in this book, it is much more than just a 3D camera.

From an electronics point of view, the Kinect sensor uses the following equipment:

+   - A microphone array
+   - An infrared emitter
+   - An infrared receiver
+   - A color camera

The sensor communicates with the PC via a standard USB 2.0 port, but it needs an additional power supply because the USB port cannot directly support the sensor’s power consumption. Be aware of this when you buy a Kinect sensor—you must buy one with a special USB/power cable. For more information, see http://www.microsoft.com/en-us/kinectforwindows/purchase/.

Figure 1-1 shows the internal architecture of a sensor.