
determines the Stage's window size, the GridPane's padding separates its children from the window's edges. To set the padding, select the GridPane, then in the Inspector's Layout section, set the Padding property's four values (which represent the TOP, RIGHT, BOTTOM and LEFT) to 14—the JavaFX recommended distance between a control and the Scene's edge.

You can specify the default amount of space between a GridPane's columns and rows with its Hgap (horizontal gap) and Vgap (vertical gap) properties, respectively. Because Scene Builder sets each GridPane row's height to 30 pixels—which is greater than the heights of this app's controls—there's already some vertical space between the components. To specify the horizontal gap between the columns, select the GridPane in the Document window's Hierarchy section, then in the Inspector's Layout section, set the Hgap property to 8—the recommended distance between the controls. If you'd like to precisely control the vertical space between components, you can reset each row's Pref Height to its default value, then set the GridPane's Vgap property.

## Step 9: Making the tipTextField and totalTextField Uneditable and Not Focusable

The tipTextField and totalTextField are used in this app only to display results, not receive text input. For this reason, they should not be interactive. You can type in a TextField only if it's "in focus"—that is, it's the control that the user is interacting with. When you click an interactive control, it receives the focus. Similarly, when you press the Tab key, the focus transfers from the current focusable control to the next one—this occurs in the order the controls were added to the GUI. Interactive controls—such as TextFields, Sliders and Buttons—are focusable by default. Non-interactive controls—like Labels—are not focusable.

In this app, the tipTextField and totalTextField are neither editable nor focusable. To make these changes, select both TextFields, then in the Inspector's Properties section uncheck the Editable and Focus Traversable properties. To select multiple controls at once, you can click the first (in the Document window's Hierarchy section or in the content panel), then hold the Shift key and click each of the others.

## Step 10: Setting the Slider's Properties

To complete the GUI, you'll now configure the Tip Calculator's Slider. By default, a Slider's range is 0.0 to 100.0 and its initial value is 0.0. This app allows only integer tip percentages in the range 0 to 30 with a default of 15. To make these changes, select the Slider, then in the Inspector's Properties section, set the Slider's Max property to 30 and the Value property to 15. We also set the Block Increment property to 5—this is the amount by which the Value property increases or decreases when the user clicks between an end of the Slider and the Slider's thumb. Save the FXML file by selecting File > Save.

Though we set the Max, Value and Block Increment properties to integer values, the Slider still produces floating-point values as the user moves its thumb. In the app's Java code, we'll restrict the Slider's values to integers when we respond to its events.

## Previewing the Final Layout

You've now completed the Tip Calculator's design. Select Preview > Show Preview in Window to view the final GUI (Fig. 12.17). When we discuss the TipCalculatorController class in Section 12.5.5, we'll show you how to specify the Calculate Button's event handler in the FXML file.

![](img/4280821619cd5e3c795c4b5e26f298e0_559_0.png)

Fig. 12.17 | Final GUI design previewed in Scene Builder.

## Specifying the Controller Class's Name

As we mentioned in Section 12.5.2, in a JavaFX FXML app, the app's controller class typically defines instance variables for interacting with controls programmatically, as well as event-handling methods. To ensure that an object of the controller class is created when the app loads the FXML file at runtime, you must specify the controller class's name in the FXML file:

- 1. Expand Scene Builder Document window's Controller section (located below the Hierarchy section in Fig. 12.3).
- 2. In the Controller Class field, type TipCalculatorController—by convention, the controller class's name starts with the same name as the FXML file (TipCalculator) and ends with Controller.

## Specifying the Calculate Button's Event-Handler Method Name

You can specify in the FXML file the names of the methods that will be called to handle specific control's events. When you select a control, the Inspector window's Code section shows all the events for which you can specify event handlers in the FXML file. When the user clicks a button, the method specified in the On Action field is called—this method is defined in the controller class you specify in Scene Builder's Controller window. Enter calculateButtonPressed in the On Action field.

## Generating a Sample Controller Class

You can have Scene Builder generate the initial controller class containing the variables you'll use to interact with controls programmatically and the empty Calculate Button event handler. Scene Builder calls this the "controller skeleton." Select View > Show Sample Controller Skeleton to generate the skeleton (Fig. 12.18). As you can see, the sample class has the class name you specified, a variable for each control that has an fx:id and an empty Calculate Button event handler. We'll discuss the @FXML annotation in Section 12.5.5. To use this skeleton to create your controller class, you can click the Copy button, then paste the contents into a file named TipCalculatorController.java in the same folder as the TipCalculator.fxml file you created in this section.

## 12.5.4 TipCalculator Class

A simple JavaFX FXML-based app has two Java source-code files. For the Tip Calculator app these are:

- TipCalculator.java—This file contains the TipCalculator class (discussed in this section), which declares the main method that loads the FXML file to create the GUI and attaches the GUI to a Scene displayed on the app’s Stage.
- TipCalculatorController.java—This file contains the TipCalculatorController class (discussed in Section 12.5.5), where you’ll specify the Slider and Button controls’ event handlers.

Figure 12.19 presents class TipCalculator. As we discussed in Section 12.5.2, the starting point for a JavaFX app is an Application subclass, so class TipCalculator extends Application (line 9). The main method calls class Application’s static launch method (line 23) to initialize the JavaFX runtime and to begin executing the app. This method causes the JavaFX runtime to create an object of the TipCalculator class and calls its start method (lines 10–19), passing the Stage object representing the window in which the app will be displayed. The JavaFX runtime creates the window.

```
// Fig. 12.19: TipCalculator.java
// Main app class that loads and displays the Tip Calculator's GUI
import javafx.application.Application;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.stage.Stage;

public class TipCalculator extends Application {
   @Override
   public void start(Stage stage) throws Exception {
      Parent root =
         FXMLLoader.load(getClass().getResource("TipCalculator.fxml"));

      Scene scene = new Scene(root); // attach scene graph to scene
      stage.setTitle("Tip Calculator"); // displayed in window's title bar
      stage.setScene(scene); // attach scene to stage
      stage.show(); // display the stage
   }

   public static void main(String[] args) {
      // create a TipCalculator object and call its start method
      launch(args);
   }
}
```

Fig. 12.19 | Main app class that loads and displays the Tip Calculator's GUI.

### Overridden Application Method start

Method start (lines 11–19) creates the GUI, attaches it to a Scene and places it on the Stage that method start receives as an argument. Lines 12–13 use class FXMLLoader’s static method load to create the GUI’s scene graph. This method:

- Returns a Parent (package javafx.scene) reference to the scene graph’s root node—this is a reference to the GUI’s GridPane in this app.
- Creates an object of the TipCalculatorController class that we specified in the FXML file.
- Initializes the controller’s instance variables for the components that are manipulated programmatically.
- Attaches the event handlers specified in the FXML to the appropriate controls. This is known as registering the event handlers and enables the controls to call the corresponding methods when the user interacts with the app.

We discuss the initialization of the controller’s instance variables and the registration of the event handlers in Section 12.5.5.

### Creating the Scene

To display the GUI, you must attach it to a Scene, then attach the Scene to the Stage that method start receives as an argument. To attach the GUI to a Scene, line 15 creates a Scene, passing root (the scene graph’s root node) as an argument to the constructor. By default, the Scene’s size is determined by the size of the scene graph’s root node. Overload-
