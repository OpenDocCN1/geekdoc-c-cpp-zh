![](bbox=[0.106, 0.093, 0.752, 0.477])

# FIGURE 17-13

In moving the previous Image controls into a user control, other changes were made. First, as previously discussed, the stylish button on the title rectangle was removed and placed in the control. In its place, although not visible, is the Label control. labelWindowTitle. This label is the target of the new event and will display the image folder. Next, note that the buttons on the title rectangle have been updated. These updated graphics were imported from the Visual Studio 10 image library. You'll find the library under the Visual Studio 10 installation folder within the Common7 folder.

![](bbox=[0.5, 0.56, 0.88, 0.8])

# FIGURE 17-14

Within the main portion of the display, the control imageRotator1 is only a portion of the display. Two labels and two buttons have been added. These are currently unused but will be in this phase of the application's completion. In fact, if you just download and run this application, you'll find that the image doesn't match the final display. However, the goal here is to run the application, and if everything is working correctly you'll see something similar to what is shown in Figure 17-14.

# Creating a Custom Dependency Property

At this point we have a tool that supports one-way communication. In transforming this to a dependency property, the first example is going to use a read-only dependency property. Thus, in the sample code all of the event-specific code is now commented out. In its place a new read-only region is added. (Note that in the final sample code that region is also commented out, replaced by a new read-write dependency property.)