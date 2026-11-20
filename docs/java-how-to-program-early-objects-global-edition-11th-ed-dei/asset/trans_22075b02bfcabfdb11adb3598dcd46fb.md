

Scene 构造函数的扩展版本允许您指定 Scene 的大小和填充（颜色、渐变或图像），它出现在 Scene 的背景中。第 16 行使用 Stage 方法 setTitle 指定出现在 Stage 窗口标题栏中的文本。第 17 行调用 Stage 方法 setScene 将 Scene 放置到 Stage 上。最后，第 18 行调用 Stage 方法 show 显示 Stage 窗口。

## 12.5.5 TipCalculatorController 类

图 12.20–12.23 展示了 TipCalculatorController 类，该类响应用户与应用的 Button 和 Slider 的交互。

### TipCalculatorController 类的 import 语句

图 12.20 显示了 TipCalculatorController 类的 import 语句。

```
// TipCalculatorController.java
/*
 * Controller that handles calculateButton and tipPercentageSlider events
 */
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.text.NumberFormat;
import javafx.beans.value.ChangeListener;
import javafx.beans.value.ObservableValue;
import javafx.event.ActionEvent;
import javafx.fxml.FXML;
import javafx.scene.control.Label;
import javafx.scene.control.Slider;
import javafx.scene.control.TextField;
```

图 12.20 TipCalculatorController 的 import 声明。

TipCalculatorController 类使用的类和接口包括：

- 包 java.math 中的类 BigDecimal（第 3 行）用于执行精确的货币计算。包 java.math 中的枚举 RoundingMode（第 4 行）用于指定在计算期间或将浮点数格式化为字符串时，BigDecimal 值如何舍入。
- 包 java.text 中的类 NumberFormat（第 5 行）提供数字格式化功能，例如特定于区域设置的货币和百分比格式。例如，在美国区域设置中，货币值 34.95 格式化为 $34.95，百分比 15 格式化为 15%。类 NumberFormat 确定您的应用运行所在系统的区域设置，然后相应地格式化货币金额和百分比。
- 您实现包 javafx.beans.value 中的接口 ChangeListener（第 6 行），以便在用户移动 Slider 的滑块时做出响应。此接口的 changed 方法接收一个实现接口 ObservableValue（第 7 行）的对象——即，一个在值更改时生成事件的值。
- Button 的事件处理程序接收一个 ActionEvent 对象（第 8 行；包 javafx.event），指示用户单击了哪个 Button。如您在第 13 章中将看到，许多 JavaFX 控件支持 ActionEvents。
- 注解 FXML（第 9 行；包 javafx.fxml）用于 JavaFX 控制器类的代码中，以标记应引用 GUI FXML 文件中 JavaFX 组件的实例变量，以及可以响应 GUI FXML 文件中 JavaFX 组件事件的方法。
- 包 javafx.scene.control（第 10–12 行）包含许多 JavaFX 控件类，包括 Label、Slider 和 TextField。

## TipCalculatorController 的静态变量和实例变量

图 12.21 的第 16–37 行展示了 TipCalculatorController 类的静态变量和实例变量。NumberFormat 对象（第 16–19 行）分别用于格式化货币值和百分比。NumberFormat 方法 getCurrencyInstance 返回一个 NumberFormat 对象，该对象使用应用运行所在系统的默认区域设置将值格式化为货币。同样，NumberFormat 方法 getPercentInstance 返回一个 NumberFormat 对象，该对象使用系统的默认区域设置将值格式化为百分比。BigDecimal 对象 tipPercentage（第 21 行）存储当前的小费百分比，并在用户单击 Calculate 按钮时用于小费计算（图 12.22）。

```
14 public class TipCalculatorController {
15 // formats for currency and percentages
16 private static final NumberFormat currency =
17 NumberFormat.getCurrencyInstance();
18 private static final NumberFormat percent =
19 NumberFormat.getPercentInstance();
20
21 private BigDecimal tipPercentage = new BigDecimal(0.15); // 15% default
22
23 // GUI controls defined in FXML and used by the controller's code
24 @FXML
25 private TextField amountTextField;
26
27 @FXML
28 private Label tipPercentageLabel;
29
30 @FXML
31 private Slider tipPercentageSlider;
32
33 @FXML
34 private TextField tipTextField;
35
36 @FXML
37 private TextField totalTextField;
38 }
```

图 12.21 | TipCalculatorController 的静态变量和实例变量。

## @FXML 注解

如第 12.5.3 节所述，此应用在其 Java 源代码中操作的每个控件都需要一个 fxid。第 24–37 行（图 12.21）声明了控制器类的相应实例变量。每个声明前面的 @FXML 注解（第 24、27、30、33 和 36 行）指示该变量名可以在描述应用 GUI 的 FXML 文件中使用。您在控制器类中指定的变量名必须与构建 GUI 时指定的 fx:id 值精确匹配。当 FXMLLoader 加载 TipCalculator.fxml 以创建 GUI 时，它还会初始化每个使用 @FXML 声明的控制器实例变量，以确保它们引用 FXML 文件中的相应 GUI 组件。

## TipCalculatorController 的 calculateButtonPressed 事件处理程序

图 12.22 展示了 TipCalculatorController 类的 calculateButtonPressed 方法，当用户单击 Calculate 按钮时会调用该方法。方法前面的 FXML 注解（第 40 行）指示该方法可以用于在描述应用 GUI 的 FXML 文件中指定控件的事件处理程序。对于生成 ActionEvent 的控件（许多 JavaFX 控件的情况均为如此），事件处理方法必须返回 void 并接收一个 ActionEvent 参数（第 41 行）。

```
// calculates and displays the tip and total amounts
@FXML
private void calculateButtonPressed(ActionEvent event) {
   try {
      BigDecimal amount = new BigDecimal(amountTextField.getText());
      BigDecimal tip = amount.multiply(tipPercentage);
      BigDecimal total = amount.add(tip);

      tipTextField.setText(currency.format(tip));
      totalTextField.setText(currency.format(total));
   }
   catch (NumberFormatException ex) {
      amountTextField.setText("Enter amount");
      amountTextField.selectAll();
      amountTextField.requestFocus();
   }
}
```

图 12.22 | TipCalculatorController 的 calculateButtonPressed 事件处理程序。

## 注册 Calculate 按钮的事件处理程序

当 FXMLLoader 加载 TipCalculator.fxml 以创建 GUI 时，它会为 Calculate 按钮的 ActionEvent 创建并注册一个事件处理程序。此事件的事件处理程序必须实现接口 EventHandler<ActionEvent>——EventHandler 是一种泛型，类似于 ArrayList（在第 7 章中介绍）。此接口包含一个返回 void 并接收 ActionEvent 参数的 handle 方法。该方法的主体随后在用户单击 Calculate 按钮时调用方法 calculateButtonPressed。FXMLLoader 会为您通过 Scene Builder 检查器窗口的 Code 部分指定的每个事件监听器执行类似任务。

## 计算并显示小费和总金额

第 43–48 行计算并显示小费和总金额。第 43 行调用 amountTextField 的 getText 方法以获取用户输入的账单金额。此字符串被传递给 BigDecimal 的构造函数，如果其参数不是数字，则会抛出 NumberFormatException。在这种情况下，第 51 行调用 amountTextField 的 setText 方法在 TextField 中显示消息 "Enter amount"。第 52 行随后调用方法 selectAll 以选择 TextField 的文本，第 53 行调用 requestFocus 以使 TextField 获得焦点。现在，用户可以立即在 amountTextField 中输入值，而无需先选择其文本。方法 getText、setText 和 selectAll 从类 TextInputControl（包 javafx.scene.control）继承到类 TextField，方法 requestFocus 从类 Node（包 javafx.scene）继承到类 TextField。

如果第 43 行未抛出异常，则第 44 行通过调用方法 multiply 将金额乘以 tipPercentage 来计算小费，第 45 行通过将小费加到账单金额来计算总金额。接下来，第 47 和 48 行使用 currency 对象的 format 方法创建表示小费和总金额的货币格式字符串，我们分别在 tipTextField 和 totalTextField 中显示它们。

## TipCalculatorController 的 initialize 方法

图 12.23 展示了 TipCalculatorController 类的 initialize 方法。此方法可用于在显示 GUI 之前配置控制器。第 60 行调用 currency 对象的 setRoundingMode 方法以指定货币值应如何舍入。值 RoundingMode.HALF_UP 表示大于或等于 .5 的值应向上舍入——例如，34.567 将格式化为 34.57，而 34.564 将格式化为 34.56。

```
// called by FXMLLoader to initialize the controller
public void initialize() {
   // 0-4 rounds down, 5-9 rounds up
   currency.setRoundingMode(RoundingMode.HALF_UP);
   // listener for changes to tipPercentageSlider's value
   tipPercentageSlider.valueProperty().addListener(
      new ChangeListener<Number>() {
         @Override
         public void changed(ObservableValue<?> ov,
            Number oldValue, Number newValue) {
            tipPercentage =
               BigDecimal.valueOf(newValue.intValue()) / 100.0;
            tipPercentageLabel.setText(percent.format(tipPercentage));
         }
      });
}
```

图 12.23 | TipCalculatorController 的 initialize 方法。

## 使用匿名内部类进行事件处理

每个 JavaFX 控件都有属性。其中一些——例如 Slider 的值——在更改时可以生成事件。对于此类事件，您必须手动注册一个实现 ChangeListener 接口（包 javafx.beans.value）的对象作为事件处理程序。

ChangeListener 是一种泛型，使用属性的类型进行特化。对 valueProperty（第 63 行）的调用返回一个 DoubleProperty（包 javafx.beans.property）

