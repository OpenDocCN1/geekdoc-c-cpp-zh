![](bbox=[0.32, 0.11, 0.72, 0.41])

Figure 2-2. Incorporating priority-based multitasking into a big loop approach

As the number of tasks that need to be handled and the complexity of these tasks increase, however, the limitations of this approach become more and more apparent. As task interactions and the exchange of data between tasks become more intricate, so even more “difficulties” have to be dealt with.

# Embedded System Software Development Strategies/Options

At its simplest, the possible choices are between the following:

+   - A bare metal implementation that does not use an (RT)OS
+   - An implementation based on an “in-project” “home-brewed” (RT)OS
+   - An open source (RT)OS
+   - A commercial (RT)OS