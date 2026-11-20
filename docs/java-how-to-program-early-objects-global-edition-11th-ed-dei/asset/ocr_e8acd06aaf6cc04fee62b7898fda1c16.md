+   - You can remove an attribute either by setting the property to its default value in Scene Builder or by manually editing the FXML.
+   - The default `fill` for a shape is black.
+   - The default stroke is a one-pixel black line.
+   - The default `strokeType` is centered, based on the stroke's thickness—half the thickness appears inside the shape's bounds and half outside. You also may display a shape's stroke completely inside or outside the shape's bounds.
+   - A line connects two endpoints specified by the properties `startX`, `startY`, `endX` and `endY`.
+   - The x- and y-coordinate values are measured by default from the top-left corner of the layout, with x-coordinates increasing left to right and y-coordinates increasing top to bottom.
+   - If you specify a Line's `layoutX` and `layoutY` properties, then the `startX`, `startY`, `endX` and `endY` properties are measured from that point.
+   - A Rectangle is displayed based on its `layoutX`, `layoutY`, width and height properties. The upper-left corner is positioned at the coordinates specified by the `layoutX` and `layoutY` properties.
+   - A Circle object is centered at the point specified by the `centerX` and `centerY` properties. The radius property determines the Circle's size around its center point.
+   - An Ellipse's center is specified by the `centerX` and `centerY` properties. Its `radiusX` and `radiusY` properties determine the Ellipse's width and height.
+   - An Arc's center is specified by the `centerX` and `centerY` properties, and the properties `radiusX` and `radiusY` determine the Arc's width and height. You must also specify the Arc's `length`, `startAngle` and `type`.

# Section 22.3.2 CSS That Styles the Two-Dimensional Shapes

+   - You specify a CSS type selector by using the JavaFX class name.
+   - When JavaFX renders an object, it combines all the CSS rules that apply to the object to determine its appearance.
+   - Colors may be specified as named colors (such as "red", "green" and "blue"), RGB colors, colors defined by their hue, saturation, brightness and alpha components and more.
+   - CSS function `rgba` defines a color based on its red, green, blue and alpha components.
+   - The `-fx-stroke-line-cap` CSS property indicates how lines should be terminated.
+   - The `-fx-fill` CSS property specifies the color or pattern that appears inside a shape.
+   - A Rectangle's `-fx-arc-width` and `-fx-arc-height` properties specify the width and height of an ellipse that is divided in half horizontally and vertically, then used to round the Rectangle's corners.
+   - A gradient defines colors that transition gradually from one color to the next.
+   - CSS function `radial-gradient` produces color changes gradually from a center point outward.
+   - To specify an image as fill, you use the CSS function `image-pattern`.
+   - A linear gradient gradually transitions between colors horizontally, vertically or diagonally.

# Section 22.4 PolyLines, Polygons and Paths

+   - A PolyLine draws a series of connected lines defined by a set of points.
+   - A Polygon draws a series of connected lines defined by a set of points and connects the last point to the first point.
+   - A Path draws a series of connected PathElements by moving to a given point, then drawing lines, arcs and curves.