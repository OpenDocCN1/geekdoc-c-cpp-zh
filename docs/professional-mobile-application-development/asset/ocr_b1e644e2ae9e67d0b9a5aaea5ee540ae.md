# Wiring Up the Controls

BlackBerry fields implement an observer pattern to handle events, meaning all fields can have a listener attached. That listener is notified when a change to the field happens. In this example, the listener is notified when the button is touched or clicked.

The listener is simply going to change the label already placed on the screen to “My New Text.” Because it’s a small amount of code, you can create and wire your listener all in the same spot:

```
btnHello.setChangeListener(new FieldChangeListener() {
    public void fieldChanged(Field field, int context) {
        lblHello.setText("My New Text");
    }
});
```

# Running in the Simulator

Clicking the Run button in the Eclipse menu bar displays the prompt shown in Figure 9-11. Select BlackBerry Simulator to run your app.

If all goes as planned, your app should look similar to the app shown in Figure 9-12. If your app does not appear, you may need to find it on the simulated BlackBerry device under the All applications section.

![](bbox=[0.093, 0.602, 0.333, 0.892])

FIGURE 9-11: Running the project

![](bbox=[0.433, 0.502, 0.713, 0.892])

FIGURE 9-12: Hello BlackBerry in the simulator