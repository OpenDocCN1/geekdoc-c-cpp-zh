![](bbox=[0.19, 0.1, 0.9, 0.54])

Figure 10.42. The opened Process Models wizard. (Reprinted with the permission of MathWorks, Inc.)

Check the following checkboxes in the System Identification Toolbox™ window to open the related plotting wizards to check the identification result:

+   - Model output
+   - Model residuals
+   - Transient resp
+   - Frequency resp

The related identification results are shown in Figures 10.43b, 10.43c, and 10.43d.

From these analyses and responses, one can find that our identified model is very close to the actual motor system, and it is good for us to continue to build a PID control system to control this DC motor to get the optimal control performances.

# ## 10.4.2 Design the PID Controller Using the MATLAB® Control System Toolbox™

It is very easy and convenient to design and tune a practical PID controller for our closed-loop motor control system by using the MATLAB® Control System Toolbox™. In this section we use MATLAB® R2015a to illustrate how to use this tool to design and tune a