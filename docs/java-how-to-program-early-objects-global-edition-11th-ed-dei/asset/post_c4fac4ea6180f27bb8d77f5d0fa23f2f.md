
Combining these results illustrates that _any_ form of control ever needed in a Java program can be expressed in terms of

- sequence
- if statement (selection)
- while statement (iteration)

and that these can be combined in only two ways—_stacking_ and _nesting_. Indeed, structured programming is the essence of simplicity.

## 5.11 (Optional) GUI and Graphics Case Study: Drawing Rectangles and Ovals

In this section, we'll discuss the **Draw Shapes** app, which demonstrates drawing rectangles and ovals using the GraphicsContext methods `strokeRect` and `strokeOval`, respectively.

### Creating the Draw Shapes App's GUI

The app's GUI is defined in DrawShapes.fxml using the techniques you learned in Sections 3.6 and 4.15, and is nearly identical to the GUI in Fig. 4.17. To build the GUI, we copied DrawShapes.fxml into a new directory and renamed it DrawShapes.fxml, then opened DrawShapes.fxml in Scene Builder and made the following changes:

- We specified DrawShapesController as the app's Controller class in the Scene Builder Document window's Controller section.
- We set the Button's Text property to Draw Rectangles (in the Inspector's Properties section) and set the Button's On Action event handler to drawRectanglesButtonPressed (Inspector's Code section).
- We dragged another Button from the Scene Builder Library's Controls section onto the ToolBar, then set that Button's Text property to Draw Ovals and set its On Action event handler to drawOvalsButtonPressed.

If necessary, review the steps presented in Sections 4.15.2–4.15.3 to make these changes.

### Class DrawShapesController

As in the prior JavaFX example, this app has two Java source-code files:

- DrawShapes.java contains the JavaFX app's main application class that loads DrawShapes.fxml and configures the DrawShapesController.
- DrawShapesController.java contains the controller class that draws either rectangles or ovals, based on which Button the user presses.

To create DrawShapes.java, we copied DrawLines.java, renamed it and made the code edits described in Section 4.15.5. We do not show DrawShapes.java, because the only changes are the class name (DrawShapes), the name of the FXML file to load (DrawShapes.fxml) and the text displayed in the stage's title bar (Draw Shapes).

Class DrawShapesController (Fig. 5.27) performs the drawing when the user clicks either of the app's Buttons. When the DrawShapes app executes, it will

- configure the DrawShapesController's canvas variable (line 9) to refer to the Canvas from DrawShapes.fxml,
- configure the method drawRectanglesButtonPressed (lines 12–15) to execute when the user presses the Draw Rectangles Button, and
- configure the method drawOvalsButtonPressed (lines 18–21) to execute when the user presses the Draw Ovals Button.

Methods drawRectanglesButtonPressed and drawOvalsButtonPressed each call method draw (lines 24–47)—passing the arguments “rectangles” or “ovals”, respectively, to indicate which shapes should be displayed.

```
// Fig. 5.27: DrawShapesController.java
// Using strokeRect and strokeOval to draw rectangles and ovals.
import javafx.event.ActionEvent;
import javafx.fxml.FXML;
import javafx.scene.canvas.Canvas;
import javafx.scene.canvas.GraphicsContext;

public class DrawShapesController {
    @FXML private Canvas canvas;

    // when user presses Draw Rectangles button, call draw for rectangles
    @FXML
    void strokeRectanglesButtonPressed(ActionEvent event) {
        draw("rectangles");
    }

    // when user presses Draw Ovals button, call draw for ovals
    @FXML
    void strokeOvalsButtonPressed(ActionEvent event) {
        draw("ovals");
    }

    // draws rectangles or ovals based on which Button the user pressed
    public void draw(String choice) {
        // get the GraphicsContext, which is used to draw on the Canvas
        GraphicsContext gc = canvas.getGraphicsContext2D();

        // clear the canvas for next set of shapes
        gc.clearRect(0, 0, canvas.getWidth(), canvas.getHeight());

        int step = 10;

        // draw 10 overlapping shapes
        for (int i = 0; i < 10; i++) {
            // pick the shape based on the user's choice
            switch (choice) {
                case "rectangles": // draw rectangles
                    gc.strokeRect(10 + i * step, 10 + i * step,
                        90 + i * step, 90 + i * step);
                    break;
                case "ovals": // draw ovals
```

Fig. 5.27 | Using strokeRect and strokeOval to draw rectangles and ovals. (Part 1 of 2.)

```
gc.strokeOval(10 + i * step, 10 + i * step,
90 + i * step, 90 + i * step);
break;
```

![](img/4280821619cd5e3c795c4b5e26f298e0_252_0.png)

![](img/4280821619cd5e3c795c4b5e26f298e0_252_1.png)

Fig. 5.27 | Using strokeRect and strokeOval to draw rectangles and ovals. (Part 2 of 2.)

Method draw performs the actual drawing. Each time the method is called, it uses GraphicsContext method clearRect to clear any prior drawing (line 29). This method clears a rectangle area by setting it to the Canvas’s background color. The method’s four arguments are the x- and y-coordinates of the rectangle’s upper-left corner and the rectangle’s width and height. In this case, we clear the entire Canvas by starting from its upper-left corner (0, 0) and using its getWidth and getHeight methods to get the Canvas’s width and height, respectively.

Lines 34–46 loop 10 times to draw 10 shapes. The nested switch statement (lines 36–45) chooses between drawing rectangles and drawing ovals. If method draw’s choice parameter contains "rectangles", then the method draws rectangles. Lines 38–39 call GraphicsContext method strokeRect, which requires four arguments. The first two represent the x- and y-coordinates of the upper-left corner of the rectangle; the next two represent the rectangle’s width and height. In this example, we start at a position 10 pixels down and 10 pixels right of the top-left corner, and every iteration of the loop moves the upper-left corner another 10 pixels down and to the right. The width and the height of the rectangle start at 90 pixels and increase by 10 pixels in each iteration.

If method draw’s choice parameter contains "ovals", the program draws ovals. It creates an imaginary rectangle called a bounding rectangle and places inside it an oval that touches the midpoints of all four sides. Method strokeOval (lines 42–43) requires the same four arguments as method strokeRect. The arguments specify the position and size of the bounding rectangle for the oval. The values passed to strokeOval in this example are the same as those passed to strokeRect in lines 38–39. Since the width and height of the bounding rectangle are identical in this example, lines 42–43 draw a circle.

## GUI and Graphics Case Study Exercises

5.1 Draw 12 concentric circles in the center of a Canvas (Fig. 5.28). The innermost circle should have a radius of 10 pixels, and each successive circle should have a radius 10 pixels larger than the previous one. Begin by finding the Canvas’s center. To determine the upper-left corner location of a given circle’s bounding rectangle, move up one radius (that is, -10 pixels) and to the left one radius (that is, -10 pixels) from the center. The bounding rectangle’s width and height are both the same as the circle’s diameter (that is, twice the radius).

![](img/4280821619cd5e3c795c4b5e26f298e0_253_0.png)

**Fig. 5.28 |** Drawing concentric circles.

5.2 Modify Exercise 5.1 so that it also displays each circle’s bounding square (Fig. 5.29).

![](img/4280821619cd5e3c795c4b5e26f298e0_253_1.png)

**Fig. 5.29 |** Drawing concentric circles and their bounding squares.

## 5.12 Wrap-Up

In this chapter, we completed our introduction to control statements, which enable you to control the flow of execution in methods. Chapter 4 discussed if, if...else and while. This chapter demonstrated for, do...while and switch. We showed that any algorithm can be developed using combinations of the sequence structure, the three types of selection statements—if, if...else and switch—and the three types of iteration statements—while, do...while and for. In this chapter and Chapter 4, we discussed how you can com-
