Figure 10-8 Attach this plug-in to an object and it will pulsate when the mouse passes over it.

![](bbox=[0.29, 0.11, 0.85, 0.35])

# About the Plug-in

This plug-in takes an object and attaches to its onmouseover and onmouseout events to create a pulsating effect. It requires the following arguments:

+   * id An object or object ID or an array of objects and/or object IDs
+   * op1 The default opacity for the object, between 0 and 100
+   * op1 The opacity to which the object should be faded, between 0 and 100
+   * msecs The number of milliseconds each full cycle should take

# Variables, Arrays, and Functions

| j | Local variable used to index into id if it is an array |
| finish | Local variable set to true if the pulsating stops |
| faded | Local variable set to true when the object is faded (or fading), otherwise false |
| id | Local variable assigned the result of calling setInterval() to be used later when clearInterval() is called |
| FA_Level | Property of id used by the Fade() plug-in to set its opacity |
| FA_Flag | Property of id used by the Fade() plug-in and set to true to indicate that a fade transition is in progress, otherwise it is false or 'undefined' |
| onmouseover | Event attached to id triggered when the mouse passes over |
| onmouseout | Event attached to id triggered when the mouse passes out |
| PulseateOn() | Subfunction that sets up the main variables |
| DoPulsate() | Subfunction that performs the transitions |
| Fade() | Plug-in to fade an object from one opacity level to another |
| setInterval() | Function to set up repeating interruptions to another function |
| clearInterval() | Function to stop the repeating interrupts |