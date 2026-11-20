

决定Stage的窗口大小，GridPane的padding将其子节点与窗口边缘分隔开。要设置padding，请选择GridPane，然后在Inspector的Layout部分中，将Padding属性的四个值（分别代表TOP、RIGHT、BOTTOM和LEFT）设置为14——这是JavaFX推荐的控件与Scene边缘之间的距离。

您可以分别使用GridPane的Hgap（水平间距）和Vgap（垂直间距）属性来指定其列和行之间的默认间距量。因为Scene Builder将每个GridPane行的高度设置为30像素——这大于此应用中控件的高度——所以组件之间已经有一些垂直空间。要指定列之间的水平间距，请在Document窗口的Hierarchy部分中选择GridPane，然后在Inspector的Layout部分中，将Hgap属性设置为8——这是控件之间推荐的距离。如果您想精确控制组件之间的垂直空间，可以将每行的Pref Height重置为其默认值，然后设置GridPane的Vgap属性。

## 步骤 9：使tipTextField和totalTextField不可编辑且不可聚焦

在本应用中，tipTextField和totalTextField仅用于显示结果，而不接收文本输入。因此，它们不应是交互式的。只有当TextField“获得焦点”时才能在其中输入文本——也就是说，它是用户正在交互的控件。当您单击交互式控件时，它会获得焦点。同样，当您按Tab键时，焦点会从当前可聚焦控件转移到下一个控件——这发生在控件添加到GUI的顺序中。交互式控件（如TextFields、Sliders和Buttons）默认可聚焦。非交互式控件（如Labels）不可聚焦。

在本应用中，tipTextField和totalTextField既不可编辑也不可聚焦。要进行这些更改，请同时选择两个TextField，然后在Inspector的Properties部分中取消勾选Editable和Focus Traversable属性。要一次选择多个控件，可以先单击第一个控件（在Document窗口的Hierarchy部分或内容面板中），然后按住Shift键并单击其他每个控件。

## 步骤 10：设置Slider的属性

为完成GUI，您现在将配置Tip Calculator的Slider。默认情况下，Slider的范围是0.0到100.0，其初始值为0.0。此应用仅允许0到30范围内的整数小费百分比，默认值为15。要进行这些更改，请选择Slider，然后在Inspector的Properties部分中，将Slider的Max属性设置为30，Value属性设置为15。我们还将Block Increment属性设置为5——这是当用户在Slider的一端和Slider的拇指之间单击时，Value属性增加或减少的量。通过选择File > Save来保存FXML文件。

尽管我们将Max、Value和Block Increment属性设置为整数值，但当用户移动其拇指时，Slider仍会生成浮点值。在应用的Java代码中，我们将在响应其事件时将Slider的值限制为整数。

## 预览最终布局

您现在已完成Tip Calculator的设计。选择Preview > Show Preview in Window以查看最终GUI（图12.17）。当我们在第12.5.5节讨论TipCalculatorController类时，我们将向您展示如何在FXML文件中指定Calculate按钮的事件处理程序。

![](img/4280821619cd5e3c795c4b5e26f298e0_559_0.png)

图12.17 | 在Scene Builder中预览的最终GUI设计。

## 指定控制器类的名称

如我们在第12.5.2节中提到的，在JavaFX FXML应用中，应用的控制器类通常定义用于以编程方式与控件交互的实例变量，以及事件处理方法。为确保在应用运行时加载FXML文件时创建控制器类的对象，您必须在FXML文件中指定控制器类的名称：

- 1. 展开Scene Builder Document窗口的Controller部分（位于图12.3的Hierarchy部分下方）。
- 2. 在Controller Class字段中，键入TipCalculatorController——按照惯例，控制器类的名称以与FXML文件（TipCalculator）相同的名称开头，并以Controller结尾。

## 指定Calculate按钮的事件处理程序方法名称

您可以在FXML文件中指定将用于处理特定控件事件的方法的名称。当您选择一个控件时，Inspector窗口的Code部分会显示您可以在FXML文件中为其指定事件处理程序的所有事件。当用户单击按钮时，会调用On Action字段中指定的方法——该方法是在您在Scene Builder的Controller窗口中指定的控制器类中定义的。在On Action字段中输入calculateButtonPressed。

## 生成示例控制器类

您可以让Scene Builder生成初始控制器类，其中包含您将用于以编程方式与控件交互的变量以及空的Calculate按钮事件处理程序。Scene Builder将此称为“控制器骨架”。选择View > Show Sample Controller Skeleton以生成骨架（图12.18）。如您所见，示例类具有您指定的类名、每个带有fx:id的控件的一个变量以及一个空的Calculate按钮事件处理程序。我们将在第12.5.5节讨论@FXML注解。要使用此骨架创建控制器类，可以单击Copy按钮，然后将内容粘贴到名为TipCalculatorController.java的文件中，该文件位于您在本节中创建的TipCalculator.fxml文件所在的同一文件夹中。

## 12.5.4 TipCalculator 类

一个基于JavaFX FXML的简单应用有两个Java源代码文件。对于Tip Calculator应用，这些文件是：

- TipCalculator.java—此文件包含TipCalculator类（在本节中讨论），该类声明main方法，用于加载FXML文件以创建GUI，并将GUI附加到显示在应用Stage上的Scene。
- TipCalculatorController.java—此文件包含TipCalculatorController类（在第12.5.5节中讨论），您将在其中指定Slider和Button控件的事件处理程序。

图12.19展示了TipCalculator类。如我们在第12.5.2节中讨论的，JavaFX应用的起点是Application子类，因此类TipCalculator extends Application（第9行）。main方法调用类Application的静态launch方法（第23行）以初始化JavaFX运行时并开始执行应用。此方法导致JavaFX运行时创建TipCalculator类的对象并调用其start方法（第10–19行），传递表示应用将显示在其中的窗口的Stage对象。JavaFX运行时创建窗口。

```
// Fig. 12.19: TipCalculator.java
// Main app class that loads and displays the Tip Calculator's GUI
import javafx.application.Application;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.stage.Stage;

public class TipCalculator extends Application {
   @Override
   public void start(Stage stage) throws Exception {
      Parent root =
         FXMLLoader.load(getClass().getResource("TipCalculator.fxml"));

      Scene scene = new Scene(root); // attach scene graph to scene
      stage.setTitle("Tip Calculator"); // displayed in window's title bar
      stage.setScene(scene); // attach scene to stage
      stage.show(); // display the stage
   }

   public static void main(String[] args) {
      // create a TipCalculator object and call its start method
      launch(args);
   }
}
```

图12.19 | 加载并显示Tip Calculator GUI的主应用类。

### 重写的Application方法 start

start方法（第11–19行）创建GUI，将其附加到Scene，并将其放置在start方法作为参数接收的Stage上。第12–13行使用类FXMLLoader的静态方法load来创建GUI的场景图。此方法：

- 返回场景图根节点的Parent（包 javafx.scene）引用——在此应用中，这是对GUI的GridPane的引用。
- 创建在FXML文件中指定的TipCalculatorController类的对象。
- 初始化控制器的实例变量，用于以编程方式操作的组件。
- 将FXML中指定的事件处理程序附加到相应的控件。这称为注册事件处理程序，并使控件在用户与应用交互时能够调用相应的方法。

我们将在第12.5.5节中讨论控制器实例变量的初始化和事件处理程序的注册。

### 创建Scene

要显示GUI，必须将其附加到Scene，然后将Scene附加到start方法作为参数接收的Stage。要将GUI附加到Scene，第15行创建一个Scene，将root（场景图的根节点）作为参数传递给构造函数。默认情况下，Scene的大小由场景图根节点的大小决定。重载-

