# DEBUGGING

MonoTouch supports both debugging in the iPhone simulator and debugging on the device. As you might expect, the debugging story is very similar to debugging through Visual Studio and supports debugging with breakpoints, catchpoints, inspection, watches, an immediate/expression evaluator, a call stack and stepping through code.

# On the Simulator

You may have noticed a similar icon right next to the “Run” cog in MonoDevelop; however, this one contains a green bug icon over the top (see Figure 2-13). This is the icon you use to run your application in debug mode. If you want to use the keyboard to do this, you can hit Cmd+Enter.

![](bbox=[0.84, 0.25, 0.95, 0.3])

You set breakpoints through MonoDevelop the same way you would in Visual Studio — by clicking to the left of the line you want to debug. When your application is running, it hits the breakpoint and highlights the line in yellow. You can then hover over the variables, as you would expect to be able to do in debugging, to inspect individual properties. You can see this in Figure 2-14.

![](bbox=[0.07, 0.43, 0.79, 0.71])

# On the Device

Debugging on the device is similar to debugging on the simulator. When you select the DebugiPhone profile within MonoDevelop (shown in Figure 2-15), you will be left with only the debug icon that is clickable. When you click this, the application compiles in debug mode and uploads to the device that is plugged in. It pops open a debugging window (shown in Figure 2-16) to say what IP address and port the device should be pointing at. This is because you will be debugging the device over Wi-Fi, so you want to make sure the device is on the same network as your machine.