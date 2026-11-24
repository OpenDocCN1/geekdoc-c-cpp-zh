# # Understanding the Main Parts of a Robot

As we said earlier, the minimum things a robot needs is a computer and an actuator. Practical robots used in industry have a bit more. Typical robots have four general types of components:

+   >> Computers
+   >> Motors and actuators
+   >> Communications
+   >> Sensors

In this section, we describe each component in turn.

# ## Computers

Computers are ubiquitous in robotics. Computers control cameras and motors, interpret the images coming in from the cameras, and read the sensors monitoring the environment around the robot.

These computers are mostly small computers called embedded systems. They may have only one dedicated function (such as monitoring the amount of current used for a specific motor), or they may be coordinating an entire set of motors in an arm, telling the other computers what to do.

Higher-level computers in the system are used for planning and receiving orders from other robots (or, say, an assembly line itself) and people. And many of these higher-level computers are programmed in Python.

# ## Motors and actuators

Adding motors and actuators makes a robot more than just a computer (such as your laptop). Motors move things and come in all sorts of types and sizes. (Refer to Book 6 for an introduction to motors.) Actuator is a term with a definition that’s a bit broader than motor’s. A motor is an actuator, and so is a memory wire, which is a type of metal that is heated to make the wire move and expand. Later, when the wire cools down, it goes back to its original size and position. The way the wire expands and contracts is similar to muscle fiber, and it has a lot of uses in the robotic industry. People use memory wire to open ventilation flaps and to change the direction of microphones and sensors. In Book 6, you use Python to make motors move.