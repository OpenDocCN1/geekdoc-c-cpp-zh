Our basic approach is simple: To manage something, you have to measure it. There are several ways to measure battery usage, and we are going to discuss two: one software-based and the other hardware-based. The software-based approach is very easy and requires only a simple program to begin collecting data (the software is a sample for this book). The hardware-based approach is the more accurate approach, but it is also the more costly because it requires buying a dedicated piece of hardware that very precisely measures battery usage from boot-up to power-down. We expect few readers to adopt this second approach, and we will describe it for the benefit of those with more stringent requirements for measuring battery usage.

# ## 2.1.1 Basic Questions to Ask

Finding a solution to any problem starts with asking the right questions. This chapter addresses the following five questions.

+   1. What factors influence battery life?
+   2. What tools are available to help measure battery usage?
+   3. What units of power ought one measure?
+   4. What do application programs do that wastes power?
+   5. What can application programmers do to save power?

The remainder of this chapter answers these questions.

# ## 2.1.2 Factors Influencing Battery Life

Getting maximum battery life requires cooperation among hardware, software, and end-user. All hardware requires power to operate, but hardware does not need to run at full power all the time. One important element of extending battery life involves reducing the power usage of each hardware component as much as possible. Even a CPU can be run at a lower power state by reducing its clock speed.

The key to managing peripherals involves having device drivers with support for different power states. Five power states are defined for devices: D0 (full on), D1 (low on), D2 (standby), D3 (sleep), and D4 (off). The only state that a device must support is D0. Other power states need to be supported to be able to save power. An application that really cares about managing the power state of individual peripherals—such as the backlight on the display screen or a wireless network adapter—can do so. Windows Mobile provides a great degree of granularity in moderating