![](bbox=[0.2, 0.1, 0.8, 0.43])

Fig. 5 User interface of the test program to control individual motors

# 3.2 Robotic arm using stepper motors

The second design of the robot was extensively influenced by the knowledge and insight gained from the servo motor based design of the robotic arm. The robotic arm was designed to move the end-effector over trays of plant material located on different levels of shelving units to capture images and the colour of the plant material and to use this information as a non-destructive measurement of plant health. To achieve this, a compact colour camera (Sony Professional, 2010), proximity and colour sensor (Parallax Home, 2010) are housed in the end-effector. Each tray measures approximately 600mm x 600mm, with each shelf located approximately 300mm above the previous shelf, with the top shelf approximately 1000mm high. The system is designed to move the arm into the trays, capture the required information and then move up to the next shelf and repeat the process on the next tray.

# 3.2.1 Mechanical design of the robotic arm

To allow the robotic arm to move vertically, a ball screw and shaft assembly is incorporated, converting rotational motion into vertical movement. The conceptual design is shown in figure 6. The arm contains a pan and tilt system at its distal end, which houses the camera, colour and proximity sensors. The operation of the arm is completely automated, continually gathering information from the sensors and capturing images for assessment and analysis. The design is based on a modified SCARA robotic arm. Designed in the 3D CAD package, Solidworks, all components where machined in-house using a CNC machine. The arm itself has been through a number of design iterations to overcome unforeseen problems and to improve the efficiency of operation. The robotic arm went through a number of design phases, with each design an improvement over the previous design iteration. In the initial concept it was intended to