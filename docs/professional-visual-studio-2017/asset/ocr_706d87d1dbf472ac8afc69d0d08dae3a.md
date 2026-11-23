resizing the image. If you want to test out this functionality, you need to use an actual device.

Along with orientation, the simulator enables you to change the resolution of the virtual device. The icon looks like a square (actually like a flat-screen desktop monitor), and when it is clicked you are presented with a list of valid screen sizes and resolutions. If you do change the resolution, it is only a simulated change. The coordinates of the points of interaction (like a touch) are converted to the coordinates that would be found if the device had the selected resolution.

# Screenshots

There are two icons related to the capturing of screenshots from within the simulator. This functionality is useful because capturing images is part of the submission process to the Windows Store.

The Gear icon is used to change the settings for the screenshot. This includes whether the screenshot will be captured to both a clipboard and a file or just to the clipboard. As well, the location of the saved files can be specified.

After the settings have been set, you can capture a screenshot as required by clicking the icon (it looks like a small camera in Figure 15-8). This takes the current image from within the simulator and stores it in the clipboard and file. The resolution of the image is dependent on the resolution set for the simulator, so be aware that your image might not be as crisp as you’d like, depending on the resolution that has been set.

# Network Simulation

One of the more important limitations that a developer needs to take into consideration is how a Windows App works under different and changing networking conditions. By using the Network Simulation capabilities of the Simulator, it is possible to test your application under various networking constraints.

To set the state of the network, click on the Network Simulation icon. The dialog shown in Figure 15-9 appears.