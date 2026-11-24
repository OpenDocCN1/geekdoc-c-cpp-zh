![](bbox=[0.11, 0.07, 0.72, 0.38])

We use the same five-step approach we used to build layered networks with Keras in Chapter 2 of this minibook.

+   1. Load and format your data.
+   2. Define your neural network model and layers.
+   3. Compile the model.
+   4. Fit and train your model.
+   5. Evaluate the model.

# Setting up the software environment

Most of the action in this chapter is, as usual, in the command line, because you still have to type code and run software. However, we’re going to display some graphics on the screen and use Matplotlib to evaluate what the machine-learning program is doing, so start a GUI (graphics user interface) if you haven’t already.

If you’re using a headless Raspberry Pi, either add a keyboard, mouse, and monitor or bring up VNC (virtual network computer) to use your computer monitor as a display for a second computer — the Raspberry Pi, in this case. Many links on the web describe how to do this and how to bring up the GUI on your main computer. For a great source of tutorials on setting up the software and connecting the Raspberry Pi, visit www.raspberrypi.org. You can download an SD Card image for the Raspberry Pi 4B running Bullseye with all the software installed by going to