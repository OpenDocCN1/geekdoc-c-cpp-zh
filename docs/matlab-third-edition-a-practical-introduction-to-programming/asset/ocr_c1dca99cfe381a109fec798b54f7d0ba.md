![](bbox=[0.333, 0.118, 0.866, 0.453])

FIGURE 13.18 Graphical user interface with a push button

# PRACTICE 13.4

Create a GUI that will convert a length from inches to centimeters. The GUI should have an editable text box in which the user enters a length in inches, and a push button that says "Convert me!". Pushing the button causes the GUI to calculate the length in centimeters and display that. The callback function that accomplishes this should leave all objects visible. That means that the user can continue converting lengths until the Figure Window is closed. The GUI should display a default length to begin with (e.g., 1 inch). For example, calling the function might bring up the Figure Window shown in Figure 13.19.

Then, when the user enters a length (e.g., 5.2 inches) and pushes the button, the Figure Window will show the new calculated length in centimeters (as seen in Figure 13.20).

Another GUI object that can be created is a slider. The slider object has a numerical value and can be controlled by either clicking on the arrows to move the value up or down, or by sliding the bar with the mouse. By default, the numerical value ranges from 0 to 1, but these values can be modified using the 'Min' and 'Max' properties.

The function guislider creates in a Figure Window a slider that has a minimum value of 0 and a maximum value of 5. It uses text boxes to show the minimum and maximum values, and also the current value of the slider.