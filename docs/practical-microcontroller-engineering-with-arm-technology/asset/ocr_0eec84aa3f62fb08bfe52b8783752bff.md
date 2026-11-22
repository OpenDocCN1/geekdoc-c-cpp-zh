![](bbox=[0.103, 0.102, 0.692, 0.442])

Figure 11.11. The running result of the project DRAFPU. (Reproduced with permission from ARM Limited. Copyright © ARM Limited.)

+   • Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

Now run the project by going to Debug/Start/Stop Debug Session and the Debug/Run menu items. In order to check the running result, one needs to go to Debug/Stop menu item to stop the project. On the opened Call Stack+Locals window, expand the data array gSData[] and you can find all 100 floating point results, as shown in Figure 11.11.

If plotting the data array gSData[], the graphic result is a sinusoidal signal with one cycle time of 2π, as shown in Figure 11.12.

![](bbox=[0.103, 0.685, 0.54, 0.925])

Figure 11.12. The plotting result for the data array gSData[]. (Reprinted with the permission of MathWorks, Inc.)