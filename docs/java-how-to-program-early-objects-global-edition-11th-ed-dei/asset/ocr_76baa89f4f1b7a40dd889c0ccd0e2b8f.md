initialize this variable. When the DrawLines app executes, it initializes the canvas variable with the Canvas object from DrawLines.fxml.

The @FXML annotation preceding the method (line 12) indicates that this method can be used in the FXML file to specify a control's event handler. When the Draw Lines app executes, it configures drawLinesButtonPressed (lines 12–22) to execute when the user presses the Draw Lines button. A button press generates an ActionEvent object that contains information about the event that occurred. The corresponding event-handling method must return void and receive one ActionEvent parameter (line 13). (We don't use the information in ActionEvent parameter in this example.)

# Getting a GraphicsContext to Draw on a Canvas

Every Canvas has a GraphicsContext object for drawing on the Canvas. You obtain the GraphicsContext by calling the Canvas's getGraphicsContext2D method (line 15):

```
GraphicsContext gc = canvas.getGraphicsContext2D();
```

By convention, the variable name gc is used for this object.

# Canvas's Coordinate System

A coordinate system (Fig. 4.27) is a scheme for identifying points. In Canvas's coordinate system, the upper-left corner has the coordinates (0, 0). An x-y coordinate pair is composed of an x-coordinate (the horizontal coordinate) and a y-coordinate (the vertical coordinate). The x-coordinate is the location moving from left to right. The y-coordinate is the vertical location moving from top to bottom. The x-axis describes every horizontal coordinate, and the y-axis describes every vertical coordinate. Coordinates indicate where graphics should be displayed. Coordinate units are measured in pixels. The term pixel stands for “picture element.” A pixel is a display monitor's smallest addressable element.

![](bbox=[0.3, 0.6, 0.7, 0.75])

Fig. 4.27 | Java coordinate system. Units are measured in pixels.

# Drawing Lines

Lines 18 and 21 in Fig. 4.26 use GraphicsContext variable gc to draw lines that diagonally connect the Canvas's corners. Class GraphicsContext's strokeLine method requires four arguments to draw a line—the first two are the start point's x-y coordinates and the last two are the end point's x-y coordinates. In line 18, the first two arguments represent the Canvas's upper-left corner and the last two represent the Canvas's bottom-right corner. Canvas methods getWidth and getHeight return the Canvas's width and height in pixels,