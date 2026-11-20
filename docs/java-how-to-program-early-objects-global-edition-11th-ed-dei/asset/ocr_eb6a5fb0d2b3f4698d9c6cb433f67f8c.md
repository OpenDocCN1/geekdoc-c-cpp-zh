a play method (line 86) that begins the animation. Calling play on the SequentialTransition automatically calls play on each animation in the sequence.

# 22.8 Timeline Animations

In this section, we continue our animation discussion with a Timeline animation that bounces a Circle object around the app’s Pane over time. A Timeline animation can change any Node property that’s modifiable. You specify how to change property values with one or more KeyFrame objects that the Timeline animation performs in sequence. For this app, we’ll specify a single KeyFrame that modifies a Circle’s location, then we’ll play that KeyFrame indefinitely. Figure 22.12 shows the app’s FXML, which defines a Circle object with a five-pixel black border and the fill color DODGERBLUE.

```
<?xml version="1.0" encoding="UTF-8"?>

<!-- Fig. 22.12: TimelineAnimation.fxml -->
<!-- FXML for a Circle that will be animated by the controller -->
<?import javafx.scene.layout.Pane?>
<?import javafx.scene.shape.Circle?>

<Pane id="Pane" fx:controller="fxapp8.TimelineAnimationController"
      prefHeight="400.0"
      prefWidth="600.0" xmlns="http://javafx.com/javafx/1"
      xmlns:fx="http://javafx.com/fxml/8.0.60">
   <fx:controller>
      <TimelineAnimationController/>
   </fx:controller>
   <children>
      <Circle fx:id="circle" fill="DODGERBLUE" layoutX="142.0" layoutY="143.0"
              radius="40.0" stroke="BLACK" strokeType="INSIDE"
              strokeWidth="5.0" />
   </children>
</Pane>
```

Fig. 22.12 | FXML for a Circle that will be animated by the controller.

The application’s controller (Fig. 22.13) configures then plays the Timeline animation in the initialize method. Lines 22–45 define the animation, line 48 specifies that the animation should cycle indefinitely (until the program terminates or the animation’s stop method is called) and line 49 plays the animation.

```
// Fig. 22.13: TimelineAnimationController.java
// Bounce a circle around a window using a Timeline animation
import javafx.security.SecureRandom;
import javafx.animation.KeyFrame;
import javafx.animation.Timeline;
import javafx.event.ActionEvent;
import javafx.event.EventHandler;
import javafx.fxml.FXML;
import javafx.geometry.Bounds;
import javafx.scene.layout.Pane;
```

Fig. 22.13 | Bounce a circle around a window using a Timeline animation. (Part 1 of 3.)