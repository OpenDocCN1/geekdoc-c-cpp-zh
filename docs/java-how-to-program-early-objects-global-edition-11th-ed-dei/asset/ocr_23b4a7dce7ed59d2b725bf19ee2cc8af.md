+   • A SequentialTransition performs a sequence of transitions—each completes, the next one in the sequence begins executing.
+   • Every Transition has a play method that begins the animation.

# Section 22.8 Timeline Animations

+   • A Timeline animation can change any Node property that’s modifiable. You specify how to change property values with one or more KeyFrame objects that the Timeline animation performs in sequence.
+   • Each KeyFrame issues an ActionEvent at a particular time in the animation. The app can respond to the event by changing a Node’s property values.
+   • Setting an animation’s cycle count to Timeline.INDEFINITE performs an animation until its stop method is called or the program terminates.

# Section 22.9 Frame-By-Frame Animation with AnimationTimer

+   • An AnimationTimer (package javafx.animation) enables you to define frame-by-frame animations. You specify how your objects should move in a given frame, then JavaFX aggregates all of the drawing operations and displays the frame.
+   • JavaFX calls the handle method of every AnimationTimer before it draws an animation frame.
+   • For smooth animation, JavaFX tries to display animation frames at 60 frames per second.
+   • Method handle receives a time stamp in nanoseconds (billions of a second) that you can use to determine the elapsed time since the last animation frame, then you can scale the movements of your objects accordingly. This enables you to define animations that operate at the same overall speed, regardless of the frame rate on a given device.
+   • Class AnimationTimer is an abstract class, so you must create a subclass to use it.

# Section 22.10 Drawing on a Canvas

+   • Package javafx.scene.canvas contains two classes: Canvas is a subclass of Node in which you can draw graphics, and GraphicsContext performs the drawing operations on a Canvas.
+   • To draw on a Canvas, you must first obtain its GraphicsContext by calling Canvas method getGraphicsContext2D.
+   • When you set a GraphicsContext’s drawing characteristics, they’re applied (as appropriate) to all subsequent shapes you draw. For example, if you call setLineWidth to specify the GraphicsContext’s line thickness, all subsequent GraphicsContext method calls that draw lines or shape borders will use this setting.
+   • GraphicsContext’s setStroke method specifies the Paint object (package javafx.scene.paint) used to draw the line. The Paint can be any of the subclasses Color, ImagePattern, LinearGradient or RadialGradient.
+   • GraphicsContext’s strokeLine method draws a line using the current Paint object that’s set as the stroke. The four arguments are the x-y coordinates of the start and end points, respectively.
+   • GraphicsContext’s setLineCap method sets line cap.
+   • GraphicsContext’s setGlobalAlpha method sets the alpha transparency of all subsequent shapes you draw.
+   • GraphicsContext’s setFill method specifies the Paint object used to fill a shape.
+   • GraphicsContext’s strokeRoundRect method draws a hollow rectangle with rounded corners.
+   • GraphicsContext’s fillRoundRect method has the same arguments as strokeRoundRect, but uses the current Paint object set as the fill to draw a filled rectangle with rounded corners.