

使用 GraphicsContext 进行绘图（两者均在 javafx.scene.canvas 包中）。本示例演示如何以特定颜色绘制一条线，并将在第 22.10 节中详细讨论 Canvas 和 GraphicsContext 类。

为了使 BorderPane 布局适应其内容，我们将其 Pref Width 和 Pref Height 属性值（如在第 13 章中所学）重置为 USE_COMPUTED_SIZE。

![](img/4280821619cd5e3c795c4b5e26f298e0_828_0.png)

图 18.18 | 带有用于以编程方式操作的控件的 fx:id 的分形 GUI。

### 工具栏及其附加控件

默认情况下，您拖到布局上的工具栏具有一个按钮。您可以将其他控件拖到工具栏上，并在必要时删除默认按钮。我们添加了一个颜色选择器控件（fx:id 为 colorPicker）、另一个按钮和一个标签（fx:id 为 levelLabel）。对于这两个按钮和标签，我们设置了如图 18.18 所示的文本。

### 颜色选择器

颜色选择器提供一个预定义的颜色选择 GUI，默认情况下允许用户通过颜色样本（小颜色方块）选择颜色。最初，所选颜色为白色。我们将在应用程序的控制器中以编程方式将其设置为蓝色。图 18.19 显示了颜色选择器的默认 GUI，以及单击颜色选择器的“自定义颜色...”链接时出现的自定义颜色 GUI。自定义颜色 GUI 允许您选择任何自定义颜色。

### 事件处理程序

当用户在默认 GUI 中选择颜色，或在自定义颜色 GUI 中自定义颜色并按下保存时，会发生 ActionEvent。在 Scene Builder 中，对于颜色选择器的 On Action 事件处理程序，我们指定了 colorSelected。此外，对于“降低级别”和“增加级别”按钮的 On Action 事件处理程序，我们分别指定了 decreaseLevelButtonPressed 和 increaseLevelButtonPressed。

![](img/4280821619cd5e3c795c4b5e26f298e0_829_0.png)

图 18.19 | 颜色选择器的预定义 GUI。

## 18.9.4（可选）FractalController 类

图 18.20 介绍了 FractalController 类，该类定义了应用程序的事件处理程序以及递归绘制 Lo 分形的方法。输出显示了分形从级别 0–5 的发展过程，然后是级别 8 和 11。如果我们关注该分形的其中一条臂，它将与整个图像相同。此属性定义分形为严格自相似。

```java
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
// other instance variables
private Color currentColor = Color.BLUE;
private int level = MIN_LEVEL; // initial fractal level
private GraphicsContext gc; // used to draw on Canvas

// initialize the controller
public void initialize() {
   levelLabel.setText("Level: " + level);
   colorPicker.setValue(currentColor); // start with purple
   gc = canvas.getGraphicsContext2D(); // get the GraphicsContext
   drawFractal();
}

// sets currentColor when user chooses a new Color
@FXML
void colorSelected(ActionEvent event) {
   currentColor = colorPicker.getValue(); // get new Color
   drawFractal();
}

// decrease level and redraw fractal
@FXML
void decreaseLevelButtonPressed(ActionEvent event) {
   if (level > MIN_LEVEL) {
      --level;
      levelLabel.setText("Level: " + level);
      drawFractal();
   }
}

// increase level and redraw fractal
@FXML
void increaseLevelButtonPressed(ActionEvent event) {
   if (level < MAX_LEVEL) {
      ++level;
      levelLabel.setText("Level: " + level);
      drawFractal();
   }
}

// Clear Canvas, set drawing color and draw the fractal
private void drawFractal() {
   gc.clearRect(0, 0, canvas.getWidth(), canvas.getHeight());
   gc.setStroke(currentColor);
   drawFractal(level, 40, 40, 350, 350);
}

// draw fractal recursively
public void drawFractal(int level, int xA, int yA, int xB, int yB) {
   // base case: draw a line connecting two given points
   if (level == 0) {
      gc.strokeLine(xA, yA, xB, yB);
   }
   else { // recursion step: determine new points, draw next level
      // calculate midpoint between (xA, yA) and (xB, yB)
      int xC = (xA + xB) / 2;
      int yC = (yA + yB) / 2;

      // calculate the fourth point (xD, yD) which forms an
      // isosceles right triangle between (xA, yA) and (xC, yC)
      // where the right angle is at (xD, yD)
      int xD = xA + (xC - xA) / 2 - (yC - yA) / 2;
      int yD = yA + (yC - yA) / 2 + (xC - xA) / 2;

      // recursively draw the Fractal
      drawFractal(level - 1, x0, y0, xA, yA);
      drawFractal(level - 1, x0, y0, xC, yC);
      drawFractal(level - 1, x0, y0, xB, yB);
   }
}
}
```

图 18.20 | 使用递归绘制“Lo 羽毛分形”。（第 1 部分，共 4 部分）

图 18.20 | 使用递归绘制“Lo 羽毛分形”。（第 2 部分，共 4 部分）

![](img/4280821619cd5e3c795c4b5e26f298e0_831_0.png)

![](img/4280821619cd5e3c795c4b5e26f298e0_831_1.png)

![](img/4280821619cd5e3c795c4b5e26f298e0_831_2.png)

![](img/4280821619cd5e3c795c4b5e26f298e0_831_3.png)

图 18.20 使用递归绘制“Lo 羽毛分形”。（第 3 部分，共 4 部分）

![](img/4280821619cd5e3c795c4b5e26f298e0_832_0.png)

图 18.20 | 使用递归绘制“Lo 羽毛分形”。（第 4 部分，共 4 部分）

### FractalController 字段：

第 14–25 行声明了类的字段：

- 常量 MIN_LEVEL 和 MAX_LEVEL（第 14–15 行）指定此应用程序可以绘制的 Lo 分形级别范围。一旦达到级别 15，分形（在此大小下）的变化就难以看清，因此我们将 15 设置为最大级别。在级别 13 及更高级别时，由于要绘制的细节，分形渲染会变慢。

- 第 18–20 行声明了 @FXML 实例变量，这些变量将引用我们以编程方式操作的 GUI 控件。请记住，这些变量由 FXMLLoader 初始化。

- 第 23 行声明 Color 变量 currentColor，并将其初始化为常量 Color.BLUE。Color 类（包 javafx.scene.paint）包含常见颜色的各种常量，并提供创建自定义颜色的方法。

- 第 24 行声明 `int` 变量 `level`，用于维护当前分形级别。

- 第 25 行声明 `GraphicsContext` 变量 `gc`，将用于在应用程序的画布上绘图。

### initialize 方法

当应用程序的方法被创建和初始化时，方法 initialize（第 28–33 行）：

- 将 `levelLabel` 的初始文本设置为指示级别 0。

- 将 `colorPicker` 的初始值设置为 `currentColor`（`Color.BLUE`）。

- 获取画布的 `GraphicsContext`，将用于以当前选定的颜色绘制线条。

- 调用 `drawFractal`（第 63–67 行）来绘制分形的级别 0。

### colorSelected 事件处理程序

当用户选择新颜色时，`colorPicker` 的 `colorSelected` 事件处理程序（第 36–40 行）使用 `colorPicker` 方法 `getValue` 获取当前选定的颜色，然后调用 `drawFractal`（第 63–67 行）以新颜色和当前 `level` 重新绘制分形。

### decreaseLevelButtonPressed 和 increaseLevelButtonPressed 事件处理程序

当用户按下“降低级别”或“增加级别”按钮时，相应的事件处理程序（第 43–50 行或 53–60 行）将执行。这些事件处理程序会降低或提高级别，相应地设置 `levelLabel` 的文本，并调用 `drawFractal`（第 63–67 行）为新的 `level` 和 `currentColor` 重新绘制分形。尝试将 `level` 降低到 `MIN_LEVEL` 以下或提高到 `MAX_LEVEL` 以上在此应用程序中不会执行任何操作。

### 无参数的 drawFractal 方法

每次调用方法 `drawFractal` 时，它都会使用 `GraphicsContext` 方法 `clearRect` 清除任何先前的绘图。该方法通过将指定区域的内容设置为画布的背景颜色来清除矩形区域。该方法的四个参数是矩形左上角的 x 和 y 坐标以及矩形的宽度和高度。在此示例中，我们清除整个画布——方法 `getWidth` 和 `getHeight` 分别返回画布的宽度和高度。

接下来，第 65 行调用 `GraphicsContext` 方法 `setStroke` 将绘图颜色设置为当前 `color`。然后第 66 行首次调用重载的递归方法 `drawFractal`（第 70–91 行）来绘制分形。

### 五个参数的 drawFractal 方法

第 70–91 行定义了创建分形的递归方法。该方法采用五个参数：要绘制的 Lo 分形级别以及四个整数，用于指定两个点的 x 和 y 坐标。此方法的基本情况（第 72 行）发生在 `level` 等于 0 时，此时第 73 行使用 `GraphicsContext` 方法 `strokeLine` 在当前对 `drawFractal` 的调用作为参数接收的两个点之间绘制一条线。

在递归步骤（第 75–90 行）中，第 77–84 行计算

- (xC, yC)——(xA, yA) 和 (xB, yB) 之间的中点，以及
- (xD, yD)——与 (xA, yA) 和 (xC, yC) 构成直角等腰三角形的点。

