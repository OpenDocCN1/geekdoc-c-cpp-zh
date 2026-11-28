code to turn the light off). When you need to turn the light on, you call the TurnLightOn method and when you need to turn the light off you call the TurnLightOff method.

+   Step 1: Start Visual Studio. Open the project named Lights in the Chap06 folder of this book's Student Sample Programs.

+   Step 2: Open the Form1 form in the Designer. The form is shown, along with the names of the important controls, in Figure 6-8.

+   Step 3: Move the PictureBox controls so one is on top of the other, as shown in Figure 6-9. (In the figure, the lightOnPictureBox control is on top, but it really does not matter which is on top.) Also, reduce the width of the form and position the button controls as shown in the figure.

# Figure 6-9 The controls repositioned and the form size adjusted

![](bbox=[0.3, 0.315, 0.5, 0.56])

+   Step 4: Program 6-2, at the end of this tutorial, shows the form's completed code. Open the code editor and type the code for the TurnLightOn and the TurnLightOff methods, shown in lines 20–42 of Program 6-2.

Let's take a closer look at the code. Line 20 is the beginning of a method named TurnLightOn. The purpose of this method is to simulate the light turning on. When this method executes, line 23 makes the lightOnPictureBox control visible, line 25 sets the lightOffPictureBox control invisible, and line 29 sets the lightStateLabel control's Text property to "ON".

Line 32 is the beginning of a method named TurnLightOff. The purpose of this method is to simulate the light turning off. When this method executes, line 35 makes the lightOffPictureBox control visible, line 38 makes the lightOnPictureBox control invisible, and line 41 sets the lightStateLabel control's Text property to "OFF".

+   Step 5: Next, you create the Click event handlers for the Button controls. Switch back to the Designer and double-click the switchButton control. This opens the code editor, and you will see an empty event handler named switchButton_Click. Complete the switchButton_Click event handler by typing the code shown in lines 46–54 in Program 6-2.

Let's review this code. The if statement in line 47 determines whether the lightOnPictureBox control is visible. If it is, it means the light is turned on, so the statement in line 49 calls the TurnLightOff method to turn the light off.