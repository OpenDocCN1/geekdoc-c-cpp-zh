![](bbox=[0.25, 0.11, 0.83, 0.41])

# Fig. 18.19 | ColorPicker's predefined GUI.

# 18.9.4 (Optional) FractalController Class

Figure 18.20 presents class FractalController, which defines the app's event handlers and the methods for drawing the Lo Fractal recursively. The outputs show the development of the fractal from levels 0–5, then for levels 8 and 11. If we focus on one of the arms of this fractal, it will be identical to the whole image. This property defines the fractal to be strictly self-similar.

```
1 // Fig. 18.20: FractalController.java
2 // Drawing the "Lo feather fractal" using recursion.
3 import javafx.event.ActionEvent;
4 import javafx.fxml.FXML;
5 import javafx.scene.canvas.Canvas;
6 import javafx.scene.canvas.GraphicsContext;
7 import javafx.scene.control.ColorPicker;
8 import javafx.scene.control.Label;
9 import javafx.scene.paint.Color;
10 import javafx.scene.shape.Line;
11
12 public class FractalController {
13 // constants
14 private static final int MIN_LEVEL = 0;
15 private static final int MAX_LEVEL = 15;
16
17 // instance variables that refer to GUI components
18 @FXML private Canvas canvas;
19 @FXML private ColorPicker colorPicker;
20 @FXML private Label levelLabel;
21
```

# Fig. 18.20 | Drawing the "Lo feather fractal" using recursion. (Part 1 of 4.)