
## Method playPauseButtonPressed

The event handler playPauseButtonPressed (lines 73–85) toggles video playback. When playing is true, line 78 sets the playPauseButton’s text to “Pause” and line 79 calls the MediaPlayer’s play method; otherwise, line 82 sets the playPauseButton’s text to “Play” and line 83 calls the MediaPlayer’s pause method.

## 8 Using Java SE 8 Lambdas to Implement the Runnables

Each of the anonymous inner classes in this controller’s initialize method can be implemented more concisely using lambdas as shown in Section 17.16.

## 22.7 Transition Animations

Animations in JavaFX apps transition a Node’s property values from one value to another in a specified amount of time. Most properties of a Node can be animated. This section focuses on several of JavaFX’s predefined Transition animations from the javafx.animation package. By default, the subclasses that define Transition animations change the values of specific Node properties. For example, a FadeTransition changes the value of a Node’s opacity property (which specifies whether the Node is opaque or transparent) over time, whereas a PathTransition changes a Node’s location by moving it along a Path over time. Though we show sample screen captures for all the animation examples, the best way to experience each is to run the examples yourself.

### 22.7.1 TransitionAnimations.fxml

Figure 22.10 shows this app’s GUI and screen captures of the running application. When you click the startButton (lines 17–19), its startButtonPressed event handler in the app’s controller creates a sequence of Transition animations for the Rectangle (lines 15–16) and plays them. The Rectangle is styled with the following CSS from the file TransitionAnimations.css:

```
Rectangle {
    -fx-stroke-width: 10;
    -fx-stroke: red;
    -fx-arc-width: 50;
    -fx-arc-height: 50;
    -fx-fill: yellow;
}
```

which produces a rounded rectangle with a 10-pixel red border and yellow fill.

```
<?xml version="1.0" encoding="UTF-8"?>
<!-- Fig. 22.10: TransitionAnimations.fxml -->
<!-- FXML for a Rectangle and Button -->
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Pane?>
<?import javafx.scene.shape.Rectangle?>
<Pane id="Pane" prefHeight="200.0" prefWidth="180.0"
 stylesheets="@TransitionAnimations.css"
 xmlns="http://javafx.com/javafx/8.0/60"
 xmlns:fx="http://javafx.com/fxml/1" >
<fx:controller="TransitionAnimationsController">
<children>
<Rectangle fx:id="rectangle" height="90.0" layoutX="45.0"
 layoutY="45.0" width="90.0" />
<Button fx:id="startButton" layoutX="38.0" layoutY="161.0"
 mnemonicParsing="false"
 onAction="#startButtonPressed" text="Start Animations" />
</children>
</Pane>
```

![](img/4280821619cd5e3c795c4b5e26f298e0_981_0.png)

![](img/4280821619cd5e3c795c4b5e26f298e0_981_1.png)

![](img/4280821619cd5e3c795c4b5e26f298e0_981_2.png)

- d) Rectangle undergoing a rotate transition

![](img/4280821619cd5e3c795c4b5e26f298e0_982_0.png)

- e) Rectangle undergoing a path transition

![](img/4280821619cd5e3c795c4b5e26f298e0_982_1.png)

- f) Rectangle undergoing a scale transition

![](img/4280821619cd5e3c795c4b5e26f298e0_982_2.png)

### Fig. 22.10 | FXML for a Rectangle and Button. (Part 3 of 3.)

### 22.7.2 TransitionAnimationsController Class

Figure 22.11 shows this app's controller class, which defines the startButton's event handler (lines 25–87). This event handler defines several animations that are played in sequence.

### Fig. 22.11 | Applying Transition animations to a Rectangle. (Part 1 of 3.)

```
1 // Fig. 22.11: TransitionAnimationsController.java
2 // Applying Transition animations to a Rectangle.
3 import javafx.animation.FadeTransition;
4 import javafx.animation.FillTransition;
5 import javafx.animation.Interpolator;
6 import javafx.animation.ParallelTransition;
import javafx.animation.PathTransition;
import javafx.animation.RotateTransition;
import javafx.animation.ScaleTransition;
import javafx.animation.SequentialTransition;
import javafx.animation.StrokeTransition;
import javafx.event.ActionEvent;
import javafx.fxml.FXML;
import javafx.scene.paint.Color;
import javafx.scene.shape.LineTo;
import javafx.scene.shape.MoveTo;
import javafx.scene.shape.Path;
import javafx.scene.shape.Rectangle;
import javafx.util.Duration;

public class TransitionAnimationsController {
@FXML private Rectangle rectangle;

// configure and start transition animations
@FXML
private void startButtonPressed(ActionEvent event) {
// transition that changes a shape's fill
FillTransition fillTransition =
new FillTransition(Duration.seconds(1));
fillTransition.setValue(Color.CYAN);
fillTransition.setCycleCount(2);

// each even cycle plays transition in reverse to restore original
fillTransition.setAutoReverse(true);

// transition that changes a shape's stroke over time
StrokeTransition strokeTransition =
new StrokeTransition(Duration.seconds(1));
strokeTransition.setValue(Color.BLUE);
strokeTransition.setCycleCount(2);
strokeTransition.setAutoReverse(true);

// parallelizes multiple transitions
ParallelTransition parallelTransition =
new ParallelTransition(fillTransition, strokeTransition);

// transition that changes a node's opacity over time
FadeTransition fadeTransition =
new FadeTransition(Duration.seconds(1));
fadeTransition.setFromValue(1.0); // opaque
fadeTransition.setToValue(0.0); // transparent
fadeTransition.setCycleCount(2);
fadeTransition.setAutoReverse(true);

// transition that rotates a node
RotateTransition rotateTransition =
new RotateTransition(Duration.seconds(1));
rotateTransition.setByAngle(360.0);
rotateTransition.setCycleCount(2);
rotateTransition.setInterpolator(Interpolator.EASE_BOTH);
rotateTransition.setAutoReverse(true);
// transition that moves a node along a Path
Path path = new Path(new MoveTo(45, 45), new LineTo(45, 0),
    new LineTo(90, 0), new LineTo(90, 90), new LineTo(0, 90));
PathTransition pathTransition = new PathTransition();
pathTransition.setDuration(Duration.seconds(2));
pathTransition.setPath(path);
pathTransition.setCycleCount(2);
pathTransition.setInterpolator(Interpolator.EASE_IN);
pathTransition.setAutoReverse(true);
// transition that scales a shape to make it larger or smaller
ScaleTransition scaleTransition = new ScaleTransition();
scaleTransition.setDuration(Duration.seconds(1));
scaleTransition.setByX(0.75);
scaleTransition.setByY(0.75);
scaleTransition.setCycleCount(2);
scaleTransition.setInterpolator(Interpolator.EASE_OUT);
scaleTransition.setAutoReverse(true);
// transition that applies a sequence of transitions to a node
SequentialTransition sequentialTransition =
    new SequentialTransition(rectangle, parallelTransition,
        fadeTransition, scaleTransition,
        translateTransition);
sequentialTransition.play(); // play the transition
}
}
```

### Fig. 22.11 | Applying Transition animations to a Rectangle. (Part 3 of 3)

### FillTransition

Lines 28–34 configure a one-second FillTransition that changes a shape’s fill color. Line 31 sets the animation cycle count to 2—this specifies the number of iterations of the transition to perform over the specified duration. Line 34 specifies that the animation should automatically play itself in reverse once the initial transition is complete. For this animation, during the first cycle the fill color changes from the original fill color to CYAN, and during the second cycle the animation transitions back to the original fill color.

### StrokeTransition

Lines 37–41 configure a one-second StrokeTransition that changes a shape’s stroke color. Line 39 specifies the color (BLUE) to which the stroke will transition. Line 40 sets the animation cycle count to 2, and line 41 specifies that the animation should automatically play itself in reverse once the initial transition is complete. For this animation, during the first cycle the stroke color changes from the original stroke color to BLUE, and during the second cycle the animation transitions back to the original stroke color.
