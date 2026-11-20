

## 类的属性

JavaFX 大量使用属性。属性是通过创建遵循特定命名约定的 set 和 get 方法来定义的。一般来说，定义读/写属性的方法对形式如下：

```
public final void setPropertyName(Type propertyName)
public final Type getPropertyName()
```

通常，此类方法会操作与属性同名的相应私有实例变量，但这不是必须的。例如，方法 setHour 和 getHour 共同表示名为 hour 的属性，通常会操作一个名为 hour 的私有实例变量。如果属性表示布尔值，其 get 方法名称通常以 “is” 而非 “get” 开头——例如，ArrayList 方法 isEmpty。

> 软件工程观察 13.2
> 定义属性的方法应声明为 final，以防止子类重写这些方法，否则可能导致客户端代码出现意外结果。

## 属性绑定

JavaFX 属性的实现方式使其可观察——当属性值发生变化时，其他对象可以相应地做出响应。这与事件处理类似。响应属性变化的一种方式是通过属性绑定，它使一个对象的属性在另一个对象的属性发生变化时能够更新。例如，当用户移动 Slider 的滑块时，你将使用属性绑定来使 TextField 显示相应 Slider 的当前值。属性绑定不仅限于 JavaFX 控件。包 javafx.beans.property 包含许多类，你可以使用这些类在自己的类中定义可绑定属性。

## 属性监听器

属性监听器与属性绑定类似。属性监听器是一种事件处理程序，当属性值发生变化时会被调用。在事件处理程序中，你可以以适合你的应用的方式响应属性变化。在这个应用中，当 Slider 的值发生变化时，属性监听器会将该值存储在相应的实例变量中，根据所有四个 Slider 的值创建一个新的 Color，并将该 Color 设置为显示当前颜色的 Rectangle 对象的填充颜色。有关属性、属性绑定和属性监听器的更多信息，请访问：

```
http://docs.oracle.com/javase/8/javafx/properties-binding-tutorial/binding.htm
```

## 13.4.2 构建 GUI

在本节中，我们将讨论颜色选择器应用的 GUI。与第 12 章中提供的精确步骤不同，我们将提供构建 GUI 的一般说明，并专注于新概念的具体细节。在构建 GUI 时，请记住，通过 Scene Builder 文档窗口的层级部分来操作布局和控件，通常比直接在舞台设计区域中操作更容易。在继续之前，打开 Scene Builder 并创建一个名为 ColorChooser.fxml 的 FXML 文件。

## 此应用控件的 fx:id 属性值

图 13.9 显示了颜色选择器应用中以编程方式操作的控件的 fx:id 属性。在构建 GUI 时，你应在 FXML 文档中设置相应的 fx:id 属性，如第 12 章所学。

![](img/4280821619cd5e3c795c4b5e26f298e0_590_0.png)

图 13.9 | 颜色选择器应用中标记了其 fx:id 的以编程方式操作的控件。

### 步骤 1：添加 GridPane

从库窗口的容器部分将一个 GridPane 拖动到 Scene Builder 的内容面板上。

### 步骤 2：配置 GridPane

此应用的 GridPane 需要四行四列。使用你之前学过的技术向 GridPane 添加两列和一行。将 GridPane 的 Hgap 和 Padding 属性设置为 8，以便将 GridPane 从舞台边缘缩进，并在其列之间提供空间。

### 步骤 3：添加控件

以图 13.9 为指南，将标签、滑块、文本字段、一个圆和一个矩形添加到 GridPane 中——圆和矩形位于 Scene Builder 库的形状部分。添加圆和矩形时，将两者都放置在最右列的第一行。请务必先添加圆，再添加矩形，以便圆在布局中位于矩形后面。按所示设置标签和文本字段的文本，并在添加每个控件时设置所有适当的 fx:id 属性。

### 步骤 4：配置滑块

对于红色、绿色和蓝色滑块，将 Max 属性设置为 255（RGBA 颜色方案中给定颜色的最大量）。对于 alpha 滑块，将其 Max 属性设置为 1.0（RGB 颜色方案中的最大不透明度）。

### 步骤 5：配置文本字段

将所有文本字段的 Pref Width 属性设置为 50。

### 步骤 6：配置矩形

将矩形的 Width 和 Height 属性设置为 100，然后将其 Row Span 属性设置为 Remainder，以便它跨越所有四行。

### 步骤 7：配置圆

将圆的 Radius 属性设置为 40，然后将其 Row Span 属性设置为 Remainder，以便它跨越所有四行。

### 步骤 8：配置行

将所有四列的 Pref Height 属性设置为 USE_COMPUTED_SIZE，以便行的高度仅与其内容一样高。

### 步骤 9：配置列

将所有四列的 Pref Width 属性设置为 USE_COMPUTED_SIZE，以便列的宽度仅与其内容一样宽。对于最左列，将 Halignment 属性设置为 RIGHT。对于最右列，将 Alignment 属性设置为 CENTER。

### 步骤 10：配置 GridPane

将 GridPane 的 Pref Width 和 Pref Height 属性设置为 USE_COMPUTED_SIZE，以便它根据其内容自行调整大小。你的 GUI 现在应如图 13.9 所示。

### 步骤 11：指定控制器类的名称

为确保在应用运行时加载 FXML 文件时创建控制器类的对象，请在 FXML 文件中将 ColorChooserController 指定为控制器类的名称，如你之前所做的那样。

### 步骤 12：生成示例控制器类

选择 视图 > 显示示例控制器骨架，然后将此代码复制到 ColorChooserController.java 文件中，并将该文件存储在与 ColorChooser.fxml 相同的文件夹中。我们将在第 13.4.4 节中显示完成的 ColorChooserController 类。

## 13.4.3 ColorChooser Application 的子类

图 13.6 显示了启动应用的 ColorChooser Application 子类。此类加载 FXML 并显示应用，如之前的 JavaFX 示例所示。

```
// Fig. 13.8: ColorChooser.java
// Main application class that loads and displays the ColorChooser's GUI.
import javafx.application.Application;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.stage.Stage;

public class ColorChooser extends Application {
   @Override
   public void start(Stage stage) throws Exception {
      Parent root =
         FXMLLoader.load(getClass().getResource("ColorChooser.fxml"));
14
15     Scene scene = new Scene(root);
16     stage.setTitle("Color Chooser");
17     stage.setScene(scene);
18     stage.show();
19 }
20
21 public static void main(String[] args) {
22     launch(args);
23 }
24 }
```

图 13.10 加载并显示颜色选择器 GUI 的应用程序类。（第 1 部分，共 2 部分）。

图 13.10 | 加载并显示颜色选择器 GUI 的应用程序类。（第 2 部分，共 2 部分。）

## 13.4.4 ColorChooserController 类

图 13.11 显示了带有此应用新功能的 ColorChooserController 类的最终版本。

```
1 // Fig. 13.9: ColorChooserController.java
2 // Controller for the ColorChooser app
3
4 import javafx.beans.value.ChangeListener;
5 import javafx.beans.value.ObservableValue;
6 import javafx.fxml.FXML;
7 import javafx.scene.control.Slider;
8 import javafx.scene.control.TextField;
9 import javafx.scene.paint.Color;
10 import javafx.scene.shape.Rectangle;
11
12 public class ColorChooserController {
13 // instance variables for interacting with GUI components
14 @FXML private Slider redSlider;
15 @FXML private Slider greenSlider;
16 @FXML private Slider blueSlider;
17 @FXML private Slider alphaSlider;
18
19 @FXML private TextField redTextField;
20 @FXML private TextField greenTextField;
21 @FXML private TextField blueTextField;
22 @FXML private TextField alphaTextField;
23 @FXML private Rectangle colorRectangle;
24
25 // instance variables for managing
26 private int red = 0;
27 private int green = 0;
28 private int blue = 0;
29 private double alpha = 1.0;
30
31 public void initialize() {
32 // bind TextField values to corresponding Slider values
33 redTextField.textProperty().bind(
34 redSlider.valueProperty().asString("%0.0f"));
```

图 13.11 | 颜色选择器应用的控制器。（第 1 部分，共 2 部分。）

