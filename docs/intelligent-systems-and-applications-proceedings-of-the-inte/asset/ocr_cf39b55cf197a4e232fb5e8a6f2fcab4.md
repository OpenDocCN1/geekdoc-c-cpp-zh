![](bbox=[0.265, 0.078, 0.755, 0.345])

# Fig. 2. The concept of button mode.

**Button Mode** The button mode is more complex than the cursor mode. Figure 2 shows the graphic user interface for the button mode. In the initial state, users also draw a curve on the screen to create the interactive zone for applications. However, when the interactive zone is generated, the layout of the application is changed by OHI. In the button mode, the OHI places the interactive buttons within the application on the curve line drawn by users. If the size of the buttons is too large to fit the interactive zone, the OHI adjusts the size of the interactive buttons to fit the size of the interactive zone. The button mode also allows one-handed operation, because the entire interactive zone can be covered by the user’s thumb.

To show the operation of OHI within an application, OHI is integrated into a camera application, because users usually use one hand to operate the camera on mobile devices. The example is presented as follows.

# 3.2 Examples of OHI Implementation

Figure 3 shows the integration of the cursor mode and a camera application. In the normal mode, there are four buttons on the screen. The first button is pressed to change the mode between button mode and cursor mode, the second button switches the camera application to the gallery application, the third button is a picture button, and the fourth button is a record button. If the mode is changed to cursor mode, a new button is added in the second place, to restore the application.