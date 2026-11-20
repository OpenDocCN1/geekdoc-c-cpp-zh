respectively. In line 21, the first two arguments represent the Canvas's upper-right corner and the last two represent the Canvas's bottom-left corner.

# 4.15.5 Class DrawLines—The Main Application Class

Figure 4.28 shows class DrawLines—the app's main-application class that begins the program's execution, creates the GUI from the FXML file, creates and configures the controller-class object and displays the GUI in a window. Every JavaFX app we present in this book uses a similar main class in which we make only three code changes (separate from the comments)—the class name (line 9), the FXML filename (line 14) and the text that's displayed in the application window's title bar (line 17). This class uses various concepts that we discuss in later chapters. For now, use class DrawLines as a template for the main-application class in each GUI and Graphics Case Study example and exercise. Simply copy it, rename it, then edit lines 9, 14 and 17. We discuss the details of a JavaFX app's main-application class in Section 12.5.4.

```
1 // Fig. 4.28: DrawLines.java
2 // Main application class that loads and displays the DrawLines GUI.
3
4 import javafx.application.Application;
5 import javafx.fxml.FXMLLoader;
6 import javafx.scene.Parent;
7 import javafx.scene.Scene;
8 import javafx.stage.Stage;
9
10 public class DrawLines extends Application {
11 @Override
12 public void start(Stage stage) throws Exception {
13 // loads DrawLines.fxml and creates the DrawLinesController
14 Parent root =
15 FXMLLoader.load(getClass().getResource("DrawLines.fxml"));
16
17 Scene scene = new Scene(root); // attach scene graph to scene
18 stage.setTitle("Draw Lines"); // displayed in window's title bar
19 stage.setScene(scene); // attach scene to stage
20 stage.show(); // display the stage
21 }
22
23 // application execution starts here
24 public static void main(String[] args) {
25 launch(args); // create a DrawLines object and call its start method
26 }
```

Fig. 4.28 | Main application class that loads and displays the Draw Lines GUI.

# GUI and Graphics Case Study Exercises

# 4.1

+   a) Create the design in Fig. 4.29. This design draws lines from the top-left corner, fanning them out until they cover the upper-left half of the Canvas. One approach is to divide the width and height into an equal number of steps (we found 20 steps works well). The