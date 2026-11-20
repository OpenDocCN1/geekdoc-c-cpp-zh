
## Creating a New Project

Begin by opening a new NetBeans project. Select File > New Project... In the New Project dialog, choose Java from the Categories list and Java Application from the Projects list then click Next >. Specify ColorChooser as the project name and uncheck the Create Main Class checkbox. You can also specify the location of your project in the Project Location field. Click Finish to create the project.

## Adding a New Subclass of JFrame to the Project

In the IDE's Projects tab just below the File menu and toolbar (Fig. 1.2), expand the Source Packages node. Right-click the <default package> node that appears and select New > JFrame Form. In the New JFrame Form dialog, specify ColorChooser as the class name and click Finish. This subclass of JFrame will display the application's GUI components. The NetBeans window should now appear similar to Fig. 1.3 with the ColorChooser class shown in Design view. The Source and Design buttons at the top of the ColorChooser.java window allow you to switch between editing the source code and designing the GUI.

![](img/7bdfb16b216e105fe58410de9f72b932_1470_0.png)

Fig. 1.2 Adding a new JFrame Form to the ColorChooser project.

Design view shows only the ColorChooser's client area (i.e., the area that will appear inside the window's borders). To build a GUI visually, you can drag GUI components from the Palette window onto the client area. You can configure the properties of each component by selecting it, then modifying the property values that appear in the Properties window (Fig. 1.3). When you select a component, the Properties window displays three buttons—Properties, Bindings, Events, Code (see Fig. 1.4)—that enable you to configure various aspects of the component.

Projects tab ColorChooser.java shown in Design view Client area Palette window

![](img/7bdfb16b216e105fe58410de9f72b932_1471_0.png)

Properties window

Fig. 1.3 | Class ColorChooser shown in the NetBeans Design view.

![](img/7bdfb16b216e105fe58410de9f72b932_1471_1.png)

Fig. 1.4 | Properties window with buttons that enable you to configure various aspects of the component.

## Build the GUI

Drag three Sliders (objects of class JSlider) from the Palette onto the JFrame (you may need to scroll through the Palette). As you drag components near the edges of the client area or near other components, NetBeans displays guide lines (Fig. 1.5) that show you the recommended distances and alignments between the component you’re dragging, the edges of the client area and other components. As you follow the steps to build the GUI, use the guide lines to arrange the components into three rows and three columns as in Fig. 1.6. Next, rename the JSlider1s to redJSlider1, greenJSlider1 and blueJSlider1. To do so, select the first JSlider1, then click the Code button in the Properties window and change the Variable Name property to redJSlider. Repeat this process to rename the other two JSliders. Then, click the Properties button in the Properties window, select each JSlider and change its maximum property to 255 so that it will produce values in the range 0–255, and change its value property to 0 so the JSlider’s thumb will initially be at the left of the JSlider.

![](img/7bdfb16b216e105fe58410de9f72b932_1472_0.png)

Fig. 1.5 | Positioning the first JTextField.

![](img/7bdfb16b216e105fe58410de9f72b932_1472_1.png)

Fig. 1.6 | Layout of the JLabels, JSliders and JTextFields.

Drag three Labels (objects of class JLabel) from the Palette to the JFrame to label each JSlider with the color it represents. Name the JLabels redJLabel, greenJLabel and blueJLabel, respectively. Each JLabel should be placed to the left of the corresponding JSlider (Fig. 1.6). Change each JLabel’s text property either by double clicking the JLabel and typing the new text, or by selecting the JLabel and changing the text property in the Properties window.

Add a Text Field (an object of class JTextField) next to each of the JSliders to display the value of the slider. Name the JTextFields redTextField, greenTextField and blueTextField, respectively. Change each JTextField’s text property to 0 using the same techniques as you did for the JLabels. Change each JTextField’s columns property to 4. To align each Label, Slider and Text Field nicely, you can select them by dragging the mouse across all three and use the alignment buttons at the top of the Design window.

Next, add a Panel named colorPanel to the right of this group of components. Use the guide lines as shown in Fig. 1.7 to place the JPanel. Change this JPanel’s background color to black (the initially selected color, RGB color). Finally, drag the bottom-right border of the client area toward the top-left of the Design area until you see the snap-to lines that show the recommended client area dimensions (which are based on the components in the client area) as shown in Fig. 1.8.

![](img/7bdfb16b216e105fe58410de9f72b932_1473_0.png)

Fig. 1.7 | Positioning the JPanel.

![](img/7bdfb16b216e105fe58410de9f72b932_1473_1.png)

Fig. 1.8 | Setting the height of the client area.

## Editing the Source Code and Adding Event Handlers

The IDE automatically generated the GUI code, including methods for initializing components and aligning them using the GroupLayout layout manager. We must add the desired functionality to the components’ event handlers. To add an event handler for a component, right click it and position the mouse over the Events option in the pop-up menu. You can then select the category of event you wish to handle and the specific event within that category. For example, to add the JSlider event handlers for this example, right click each JSlider and select Events > Change > stateChanged. When you do this, NetBeans adds a ChangeListener to the JSliders and switches from Design view to Source view where you can place code in the event handler. Use the Design button to return to Design view and repeat the preceding steps to add the event handlers for the other two JSliders. To complete the event handlers, first add the method in Fig. 1.9 following the class’s constructor. In each JSlider event handler set the corresponding JTextField to the new value of the JSlider, then call method changeColor. Figure 1.10 shows the completed ColorChooser class as it’s generated in NetBeans. We did not restyle the code to match our coding conventions that you’ve seen throughout the book. You can now run the program to see it in action. Drag each slider and watch the colorPanel’s background color change.

Method initComponents (lines 39–162) was entirely generated by NetBeans based on your interactions with the GUI designer. This method contains the code that creates and formats the GUI. Lines 41–93 construct and initialize the GUI components. Lines 95–161 specify the layout of those components using GroupLayout. Lines 108–136 specify the horizontal group and lines 137–159 specify the vertical group. Notice how complex the code is. More and more software development is done with tools that generate complex code like this, saving you the time and effort of doing it yourself.

We manually added the changeColor method in lines 25–30. When the user moves the thumb on one of the JSliders, the JSlider's event handler sets the text in its corresponding JTextField to the JSlider's new value (lines 166, 172 and 178), then calls method changeColor (lines 167, 173 and 179) to update the colorJPanel's background color. Method changeColor gets the current value of each JSlider (lines 28–29) and uses these values as the arguments to the Color constructor to create a new Color.

```
// changes the colorJPanel's background color based on the current
// values of the JSliders
public void changeColor()
{
   colorJPanel.setBackground( new java.awt.Color(
      redJSlider.getValue(), greenJSlider.getValue(),
      blueJSlider.getValue() ) );
} // end method changeColor
```

Fig. 1.9 | Method that changes the colorJPanel's background color based on the values of the three JSliders.

```
/*
 * To change this template, choose Tools | Templates
 * and open the template in the editor.
 */
/*
 * ColorChooser.java
 *
 * Created on Feb 8, 2011, 9:20:27 AM
 */
/**
 *
 * @author Paul Deitel
 */
public class ColorChooser extends javax.swing.JFrame {

   /** Creates new form ColorChooser */
   public ColorChooser() {
      initComponents();
   }

   // changes the colorJPanel's background color based on the current
   // values of the JSliders
   public void changeColor() {
   {
```

Fig. 1.10 | ColorChooser class that uses GroupLayout for its GUI layout. (Part 1 of 6.)
