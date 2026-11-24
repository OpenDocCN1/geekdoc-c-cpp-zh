# CONTROLLING A ROBOT WITH COMPUTER VISION

Hanno Sander

# Introduction

The Propeller is powerful enough to capture and analyze video. In this chapter, I’ll look at two vision technologies that can control a robot with computer vision. Here’s what we are going to cover in this chapter:

+   ■ Computer vision: Seeing and understanding the world one pixel at a time
+   ■ Using computer vision in our robot to interact with people
+   ■ Developing a vision engine that runs on the Propeller: PropCV
+   ■ Integrating with OpenCV for state-of-the-art computer vision

**Resources:** Demo code and other resources for this chapter are available for free download from ftp.propeller-chip.com/POMProp/Chapter_07.

# VISION-GUIDED ROBOTS

It’s time to build more sophisticated robots. With today’s technology, our robots should no longer require us to program their every move or steer them via remote control. Instead of stumbling through the world with touch and proximity sensors, our robots should stand up and watch where they’re going. The future of vision-guided robots is bright. Let’s see how we’ll get there.

The Propeller provides a great entry into vision-guided robots. It’s powerful enough to process video and has enough memory to perform simple vision algorithms. But