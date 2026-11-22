# INTERVIEW Q5: IF YOU WERE DOING THE PROJECT AGAIN, IS THERE ANYTHING YOU WOULD DO DIFFERENTLY?

I would have a look at the data model first (in terms of a natural/appropriate representation), and express the algorithm starting from there. The original serial code was completely decomposed in an object-oriented manner. Not that OOP is not great with ArBB, but the original decomposed code was relatively complicated because of the scattered storage model. It was a long path to find that this isn’t great in terms of data parallelism (local access, alignment, and so on) in general.

# THE HANDS-ON PROJECT

This section leads you through the steps to change the serial version of the track-fitting code to use ArBB. Two modules, the driver driver.cpp and the filter serial_RF.cpp, will be converted to using ArBB. This example takes one significant shortcut: the ArBB version of the filter is provided “ready-made.” You still have the opportunity of going through the four steps to add ArBB, because the filter driver code has to be “ArBB-ized.”

# The Activities

Figure 15-15 shows the steps to perform. You start with a serial version of the code and progressively convert the program to use ArBB. The most significant parts of the hands-on are in Activity 15-3 to Activity 15-6. The steps you take here are typical of the steps you can take when adding ArBB to any project.

![](bbox=[0.08, 0.585, 0.92, 0.925])

FIGURE 15-15: The steps of the hands-on activities