+   - ArcTo—Draws an arc from the previous PathElement's endpoint to the specified location. We'll discuss this in more detail momentarily.

+   - ClosePath—Closes the path by drawing a straight line from the end point of the last PathElement to the start point of the first PathElement.

Other PathElements not covered here include LineTo, HLineTo, VLineTo, CubicCurveTo and QuadCurveTo.

When the user clicks the Pane, line 49 checks whether the Path contains elements. If not, line 50 moves the starting point of the path to the mouse-click location by adding a MoveTo element to the path's PathElements collection. Then line 51 adds a new ClosePath element to complete the path. For each subsequent mouse-click event, lines 55-60 create an ArcTo element and line 62 inserts it before the ClosePath element by calling the PathElements collection's add method that receives an index as its first argument.

Lines 56-57 set the ArcTo element's end point to the MouseEvent's coordinates. The arc is drawn as a piece of an ellipse for which you specify the horizontal radius and vertical radius (lines 58-59). Line 60 sets the ArcTo's sweepFlag, which determines whether the arc sweeps in the positive angle direction (true; counter clockwise) or the negative angle direction (false; clockwise). By default, an ArcTo element is drawn as the shortest arc between the last PathElement's end point and the point specified by the ArcTo element. To sweep the arc the long way around the ellipse, set the ArcTo's largeArcFlag to true. For each mouse click, line 61 reverses the value of our controller class's sweepFlag variable so that the ArcTo elements toggle between positive and negative angles for variety.

# Method shapeRadioButtonSelected

When the user clicks a shape RadioButton, lines 70-71 set the controller's shapeType instance variable, then line 72 calls method displayShape to display the selected shape. Try creating a PolyLine of several points, then changing to the Polygon and Path to see how the points are used in each shape.

# Method displayShape

Lines 77-79 simply set the visibility of the three shapes, based on the current shapeType. The currently selected shape's visibility is set to true to display the shape, and the other shapes' visibility is set to false to hide those shapes.

# Method clearButtonPressed

When the user clicks the Clear Button, lines 85-86 clear the polyLine's and polygon's collections of points, and line 87 clears the path's collection of PathElements. The user can then begin drawing a new shape by clicking the Pane.

# 22.5 Transforms

A transform can be applied to any UI element to reposition or reorient the element. The built-in JavaFX transforms are subclasses of Transform. Some of these subclasses include:

+   - Translate—moves an object to a new location.

+   - Rotate—rotates an object around a point and by a specified rotation angle.

+   - Scale—scales an object's size by the specified amounts.