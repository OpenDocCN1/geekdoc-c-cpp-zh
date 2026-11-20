
## 22.3.2 CSS That Styles the Two-Dimensional Shapes

Figure 22.4 shows the CSS for the BasicShapes app. In this CSS file, we define two CSS rules with ID selectors (#line1 and #line2) to style the app's two Line objects. The remaining rules use type selectors, which apply to all objects of a given type. You specify a type selector by using the JavaFX class name.

```
/* Fig. 22.4: BasicShapes.css */
/* CSS that styles various two-dimensional shapes */

Line, Rectangle, Circle, Ellipse, Arc {
    -fx-stroke-width: 10;
}

#line1 {
    -fx-stroke: red;
}

#line2 {
    -fx-stroke: rgba(0%, 50%, 0%, 0.5);
    -fx-stroke-line-cap: round;
}

Rectangle {
    -fx-stroke: red;
    -fx-arc-width: 50;
    -fx-arc-height: 50;
    -fx-fill: yellow;
}

Circle {
    -fx-stroke: blue;
    -fx-fill: radial-gradient(center 50% 50%, radius 60%, white, red);
}

Ellipse {
    -fx-stroke: green;
    -fx-fill: image-pattern("yellowflowers.png");
}

Arc {
    -fx-stroke: purple;
    -fx-fill: linear-gradient(to right, cyan, white);
}
```

Fig. 22.4 | CSS that styles various two-dimensional shapes.

## Specifying Common Attributes for Various Objects

The CSS rule in lines 4–6 defines the -fx-stroke-width CSS property for all the shapes in the app—this property specifies the thickness of the Lines and the border thickness of all the other shapes. To apply this rule to multiple shapes we use CSS type selectors in a comma-separated list. So, line 4 indicates that the rule in lines 4–6 should be applied to all objects of types Line, Rectangle, Circle, Ellipse and Arc in the GUI.

## Styling the Lines

The CSS rule in lines 8–10 sets the -fx-stroke to the solid color red. This rule applies to the Line with the fx:id "line1". This rule is in addition to the rule at lines 4–6, which sets the stroke width for all Lines (and all the other shapes). When JavaFX renders an object, it combines all the CSS rules that apply to the object to determine its appearance. This rule applies to the Line with the fx:id "line1". Colors may be specified as

- named colors (such as "red", "green" and "blue"),
- colors defined by their red, green, blue and alpha (transparency) components,
- colors defined by their hue, saturation, brightness and alpha components,

and more. For details on all the ways to specify color in CSS, see

```
https://docs.oracle.com/javase/8/javafx/api/javafx/scene/doc-files/cssref.html#typecolor
```

The CSS rule in lines 12–15 applies to the Line with the fx:id "line2". For this rule, we specified the -fx-stroke property's color using the CSS function rgba, which defines a color based on its red, green, blue and alpha (transparency) components. Here we used the version of rgba that receives percentages from 0% to 100% specifying the amount of red, green and blue in the color, and a value from 0.0 (transparent) to 1.0 (opaque) for the alpha component. Line 13 produces a semitransparent green line. You can see the interaction between the two Lines' colors at the intersection point in Fig. 22.3's output windows. The -fx-stroke-line-cap CSS property (line 14) indicates that the ends of the Line should be rounded—the rounding effect becomes more noticeable with thicker strokes.

## Styling the Rectangle

For Rectangles, Circles, Ellipses and Arcs you can specify both the -fx-stroke for the shapes' borders and the -fx-fill, which specifies the color or pattern that appears inside the shape. The rule in lines 17–22 uses a CSS type selector to indicate that all Rectangles should have red borders (line 18) and yellow fill (line 21). Lines 19–20 define the Rectangle's -fx-arc-width and -fx-arc-height properties, which specify the width and height of an ellipse that's divided in half horizontally and vertically, then used to round the Rectangle's corners. Because these properties have the same value (50) in this app, the four corners are each one quarter of a circle with a diameter of 50.

## Styling the Circle

The CSS rule at lines 24–27 applies to all Circle objects. Line 25 sets the Circle's stroke to blue. Line 26 sets the Circle's fill with a gradient—colors that transition gradually from one color to the next. You can transition between as many colors as you like and specify the points at which to change colors, called color stops. You can use gradients for any property that specifies a color. In this case, we use the CSS function radial-gradient in which the color changes gradually from a center point outward. The fill

```
-fx-fill: radial-gradient(center 50% 50%, radius 60%, white, red);
```

indicates that the gradient should begin from a center point at 50% 50%—the middle of the shape horizontally and the middle of the shape vertically. The radius specifies the distance from the center at which an even mixture of the two colors appears. This radial gradient begins with the color white in the center and ends with red at the outer edge of the Circle's fill. We'll discuss a linear gradient momentarily.

## Styling the Ellipse

The CSS rule on lines 29–32 applies to all Ellipse objects. Line 30 specifies that an Ellipse should have a green stroke. Line 31 specifies that the Ellipse's fill should be the image in the file yellowFlowers.png, which is located in this app's folder. This image is provided in the images folder with the chapter's examples—if you're building this app from scratch, copy the image into the app's folder on your system. To specify this image as fill, you use the CSS function image-pattern. [Note: At the time of this writing, Scene Builder does not display a shape's fill correctly if it's specified with a CSS image-pattern. You must run the example to see the fill, as shown in Fig. 22.3(b).]

## Styling the Arc

The CSS rule on lines 34–37 applies to all Arc objects. Line 35 specifies that an Arc should have a purple stroke. In this case, line 36

```
-fx-fill: linear-gradient(to right, cyan, white);
```

specifies that the Arc should be filled with a linear gradient—such gradients gradually transition from one color to the next horizontally, vertically or diagonally. You can transition between as many colors as you like and specify the points at which to change colors. To create a linear gradient, you use the CSS function linear-gradient. In this case, to right indicates that the gradient should start from the shape's left edge and transition through colors to the shape's right edge. We specified only two colors here—cyan at the left edge of the gradient and white at the right edge—but two or more colors can be specified in the comma-separated list. For more information on all the options for configuring radial gradients, linear gradients and image patterns, see

https://docs.oracle.com/javase/8/javafx/api/javafx/scene/doc-files/cssref.html#typaint

## 22.4 Polygons, Polylines and Paths

There are several kinds of JavaFX shapes that enable you to create custom shapes:

- Polyline—draws a series of connected lines defined by a set of points.
- Polygon—draws a series of connected lines defined by a set of points and connects the last point to the first point.
- Path—draws a series of connected PathElements by moving to a given point, then drawing lines, arcs and curves.

In the PolyShapes app, you select which shape you want to display by selecting one of the RadioButtons in the left column. You specify a shape's points by clicking throughout the AnchorPane in which the shapes are displayed.

For this example, we do not show the PolyShapes subclass of Application (located in the example's PolyShapes.java file), because it loads the FXML and displays the GUI, as demonstrated in Chapters 12 and 13.

## 22.4.1 GUI and CSS

This app's GUI (Fig. 22.5) is similar to that of the Painter app in Section 13.3. For that reason, we show only the key GUI elements' fx:id property values, rather than the complete FXML—each fx:id property value ends with the GUI element's type. In this GUI:

- The three RadioButtons are part of a ToggleGroup with the fx:id "toggleGroup". The Polyline RadioButton should be Selected by default. We also set each RadioButton's On Action event handler to shapeRadioButtonSelected.
- We dragged a Polyline, a Polygon and a Path from the Scene Builder Library's Shapes section onto the Pane that displays the shapes, and we set their fx:ids to polyline, polygon and path, respectively. We set each shape's visible property to false by selecting the shape in Scene Builder, then unchecking the Visible checkbox in the Properties inspector. We display only the shape with the selected RadioButton at runtime.
- We set the Pane's On Mouse Clicked event handler to drawingAreaMouseClicked.
- We set the Clear Button's On Action event handler to clearButtonPressed.
- We set the controller class to PolyShapesController.
- Finally, we edited the FXML to remove the Path object's <elements> and the Polyline and Polygon objects' <points>, as we'll set these programmatically in response to the user's mouse clicks and events.

![](img/4280821619cd5e3c795c4b5e26f298e0_967_0.png)

Fig. 22.5 | Polylines, Polygons and Paths. (Part 1 of 2)
