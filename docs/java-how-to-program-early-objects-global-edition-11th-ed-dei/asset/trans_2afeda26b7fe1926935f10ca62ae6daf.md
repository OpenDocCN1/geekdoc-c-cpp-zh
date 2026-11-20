

## Section 22.2.2 FXML That Defines the GUI—Introduction to XML Markup

- Each FXML document begins with an XML declaration, which must be the first line in the file and indicates that the document contains XML markup.
- Each XML attribute has a name and value separated by =, and the value is placed in quotation marks (""). Multiple name=value pairs are separated by whitespace.
- XML comments begin with <!-- and end with --> and can span multiple lines.
- An FXML import declaration specifies the fully qualified name of a JavaFX type used in the document. Such declarations are delimited by <?import ?>.
- XML documents contain elements that specify the document's structure. Most elements are delimited by a start tag and an end tag.
- A start tag consists of angle brackets (< and >) containing the element's name followed by zero or more attributes.
- An end tag consists of the element name preceded by a forward slash (/) in angle brackets.
- Every XML document must have exactly one root element that contains all the other elements.
- An FXML layout element's children element contains the child Nodes arranged by that layout.
- Empty elements use the shorthand start-tag-only notation in which the empty element's start tag ends with />, rather than >.
- An XML namespace specifies a collection of element and attribute names that you can use in the document.

## Section 22.2.3 Referencing the CSS File from FXML

- If you reference a CSS file from FXML, Scene Builder can apply the CSS rules to the GUI.
- The @ symbol—called the local resolution operator in FXML—indicates that a file is located relative to the FXML file on disk.

## Section 22.2.4 Specifying the VBox's Style Class

- To apply a CSS class to an object in Scene Builder, set the object's Style Class to the CSS class name without the dot (.).

## Section 22.2.5 Programmatically Loading CSS

- It's possible to load CSS files dynamically and add them to a Scene's collection of style sheets, which you can access via the getStyleSheets() method.

## Section 22.3 Displaying Two-Dimensional Shapes

- You can add objects of subclasses of Shape and Shape3D (package javafx.scene.shape) to a container in the JavaFX stage.
- You can add a Canvas object (package javafx.scene.canvas) to a container in the JavaFX stage, then draw on it using various Canvas methods.
- Like other Node types, you can drag shapes from the Scene Builder Library's Shapes category onto the design area, then configure them via the Properties, Layout and Code Inspectors. You also may create objects of any JavaFX Node type programmatically.

## Section 22.3.1 Defining Two-Dimensional Shapes with FXML

- For each property you can set in Scene Builder, there is a corresponding attribute in FXML.
- As you drag each shape onto your design, Scene Builder automatically configures certain properties, such as the Fill and Stroke colors for Rectangles, Circles, Ellipses and Arcs.
- You can remove an attribute either by setting the property to its default value in Scene Builder or by manually editing the FXML.
- The default `fill` for a shape is black.
- The default stroke is a one-pixel black line.
- The default `strokeType` is centered, based on the stroke's thickness—half the thickness appears inside the shape's bounds and half outside. You also may display a shape's stroke completely inside or outside the shape's bounds.
- A line connects two endpoints specified by the properties `startX`, `startY`, `endX` and `endY`.
- The x- and y-coordinate values are measured by default from the top-left corner of the layout, with x-coordinates increasing left to right and y-coordinates increasing top to bottom.
- If you specify a Line's `layoutX` and `layoutY` properties, then the `startX`, `startY`, `endX` and `endY` properties are measured from that point.
- A Rectangle is displayed based on its `layoutX`, `layoutY`, width and height properties. The upper-left corner is positioned at the coordinates specified by the `layoutX` and `layoutY` properties.
- A Circle object is centered at the point specified by the `centerX` and `centerY` properties. The radius property determines the Circle's size around its center point.
- An Ellipse's center is specified by the `centerX` and `centerY` properties. Its `radiusX` and `radiusY` properties determine the Ellipse's width and height.
- An Arc's center is specified by the `centerX` and `centerY` properties, and the properties `radiusX` and `radiusY` determine the Arc's width and height. You must also specify the Arc's `length`, `startAngle` and `type`.

## Section 22.3.2 CSS That Styles the Two-Dimensional Shapes

- You specify a CSS type selector by using the JavaFX class name.
- When JavaFX renders an object, it combines all the CSS rules that apply to the object to determine its appearance.
- Colors may be specified as named colors (such as "red", "green" and "blue"), RGB colors, colors defined by their hue, saturation, brightness and alpha components and more.
- CSS function `rgba` defines a color based on its red, green, blue and alpha components.
- The `-fx-stroke-line-cap` CSS property indicates how lines should be terminated.
- The `-fx-fill` CSS property specifies the color or pattern that appears inside a shape.
- A Rectangle's `-fx-arc-width` and `-fx-arc-height` properties specify the width and height of an ellipse that is divided in half horizontally and vertically, then used to round the Rectangle's corners.
- A gradient defines colors that transition gradually from one color to the next.
- CSS function `radial-gradient` produces color changes gradually from a center point outward.
- To specify an image as fill, you use the CSS function `image-pattern`.
- A linear gradient gradually transitions between colors horizontally, vertically or diagonally.

## Section 22.4 PolyLines, Polygons and Paths

- A PolyLine draws a series of connected lines defined by a set of points.
- A Polygon draws a series of connected lines defined by a set of points and connects the last point to the first point.
- A Path draws a series of connected PathElements by moving to a given point, then drawing lines, arcs and curves.

## Section 22.4.2 PolyshapesController Class

- A Path is represented by a collection of PathElements.
- The MoveTo subclass of PathElement moves to a specific position without drawing anything.
- The ArcTo subclass of PathElement draws an arc from the previous PathElement's endpoint to the specified location.
- The ClosePath subclass of PathElement closes the path by drawing a straight line from the end point of the last PathElement to the start point of the first PathElement.
- An ArcTo's sweepFlag determines whether the arc sweeps in the positive angle direction (true; counter clockwise) or the negative angle direction (false; clockwise).
- By default an ArcTo element is drawn as the shortest arc between the last PathElement's end point and the point specified by the ArcTo element. To sweep the arc the long way around the ellipse, set the ArcTo's largeArcFlag to true.

## Section 22.5 Transforms

- A transform can be applied to any UI element to reposition or reorient the graphic.
- A Translate transform moves an object to a new location.
- A Rotate transform rotates an object around a point and by a specified rotation angle.
- A Scale transform scales an object's size by the specified amounts.
- To create a Rotate transform, invoke class Transform's static method rotate, which returns a Rotate object. The method's first argument is the rotation angle. The method's next two arguments are the x- and y-coordinates of the point of rotation around which the Shape rotates.

## Section 22.6 Playing Video with Media, MediaPlayer and MediaViewer

- JavaFX's audio and video capabilities are located in package javafx.scene.media.
- For simple audio playback you can use class AudioClip. For audio playback with more playback controls and for video playback you can use classes Media, MediaPlayer and MediaViewer.
- For video, JavaFX supports MPEG-4 (also called MP4) and Flash Video formats.

## Section 22.6.1 VideoPlayer GUI

- MediaView is located in the Scene Builder Library's Controls section.
- ToolBar is located in the Scene Builder Library's Containers section. By default, Scene Builder adds one Button to a ToolBar when you drag the ToolBar onto your layout.

## Section 22.6.2 VideoPlayerController Class

- A Media object specifies the location of the media to play and provides access to various information about the media, such as its duration, dimensions and more.
- A MediaPlayer object loads a Media object and controls playback. In addition, a MediaPlayer transitions through its various states during media loading and playback. You can provide Runnables that execute in response to state transitions.
- A MediaView object displays the media being played by a given MediaPlayer object.
- To load a video and prepare it for playback, you must associate it with a MediaPlayer object.
- Playing multiple videos requires a separate MediaPlayer for each Media object. However, a given Media object can be associated with multiple MediaPlayers.
- A MediaPlayer does not provide a view in which to display video. For this purpose, you must associate a MediaPlayer with a MediaView. When a MediaView already exists—such as when it's created in FXML—you call the MediaView's setMediaPlayer method to perform this task.

