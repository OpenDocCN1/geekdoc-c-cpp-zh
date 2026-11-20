
下一个示例使用 Polygon 控件绘制星星，并使用 Rotate 变换创建一个随机颜色的星星圆圈。此应用的 FXML 包含一个空的 300×300 Pane 布局，其 fx:id 为 "pane"。我们还将控制器类设置为 DrawStarsController。图 22.7 显示了应用的控制器和示例输出。

initialize 方法（第 14–37 行）定义星星，应用变换并将星星附加到应用窗格上。第 16–18 行将星星的点定义为 Double 类型的数组——Polygon 中存储的点集合是用泛型集合实现的，因此必须使用 Double 类型而不是 double（回想一下，基本类型不能用于 Java 泛型）。数组中的每对值表示 Polygon 中一个点的 x 坐标和 y 坐标。我们在数组中定义了十个点。

```java
// Fig. 22.7: DrawStarsController.java
// Create a circle of stars using Polygons and Rotate transforms
import java.security.SecureRandom;
import javafx.fxml.FXML;
import javafx.scene.layout.Pane;
import javafx.scene.paint.Color;
import javafx.scene.shape.Polygon;
import javafx.scene.transform.Transform;

public class DrawStarsController {
   @FXML private Pane pane;
   private static final SecureRandom random = new SecureRandom();

   public void initialize() {
      // points that define a five-pointed star shape
      Double[] points = {205.0,150.0, 217.0,186.0, 259.0,186.0,
         223.0,204.0, 233.0,246.0, 205.0,222.0, 177.0,246.0, 187.0,204.0,
         151.0,186.0, 193.0,186.0};

      // create 18 stars
      for (int count = 0; count < 18; ++count) {
         // create a new Polygon and copy existing points into it
         Polygon newStar = new Polygon();
         newStar.getPoints().addAll(points);

         // create random Color and set as newStar's fill
         newStar.setStroke(Color.GREY);
         newStar.setFill(Color.rgb(random.nextInt(255),
            random.nextInt(255), random.nextInt(255)));

         // apply a rotation to the shape
         newStar.getTransforms().add(
            Transform.rotate(count * 20, 150, 150));
         pane.getChildren().add(newStar);
      }
   }
}
```

![](img/4280821619cd5e3c795c4b5e26f298e0_973_0.png)

图 22.7 | 使用 Polygons 和 Rotate 变换创建星星圆圈。（第 2 部分，共 2 部分）

在循环的每次迭代中，第 23–34 行使用 points 数组中的点创建一个 Polygon 并应用不同的 Rotate 变换。这会在屏幕截图中生成 Polygon 圆圈。为给每个星星生成随机颜色，我们使用 SecureRandom 对象为颜色的红、绿、蓝分量创建 0–255 之间的三个随机值，并为颜色的 Alpha 透明度值创建一个 0.0–1.0 之间的随机值。我们将这些值传递给 Color 类的静态 rgb 方法以创建一个 Color。

要对新 Polygon 应用旋转，我们将 Rotate 变换添加到 Polygon 的 Transforms 集合中（第 33–34 行）。要创建 Rotate 变换对象，我们调用 Transform 类的静态方法 rotate（第 34 行），该方法返回一个 Rotate 对象。方法的第一个参数是旋转角度。循环的每次迭代都将控制变量乘以 20 作为 rotate 方法的第一个参数，从而分配一个新的旋转角度值。方法的接下来两个参数是 Polygon 围绕其旋转的旋转点的 x 坐标和 y 坐标。星星圆圈的中心是点 (150, 150)，因为我们围绕该点旋转了所有 18 颗星星。将每个 Polygon 作为 pane 对象的新子元素添加进去，可使 Polygon 在屏幕上呈现。

## 22.6 使用 Media、MediaPlayer 和 MediaView 播放视频

当今许多最流行的应用都是多媒体密集型的。JavaFX 通过 javafx.scene.media 包中的类提供音频和视频多媒体功能：

- 对于简单的音频播放，可以使用 AudioClip 类。
- 对于具有更多播放控件的音频播放以及视频播放，可以使用 Media、MediaPlayer 和 MediaView 类。

在本节中，我们将构建一个基本视频播放器。我们将在项目的控制器类（第 22.6.2 节）中遇到 Media、MediaPlayer 和 MediaView 类时对其进行说明。本示例中使用的视频来自 NASA 的多媒体库³，并从以下网址下载：

```
http://www.nasa.gov/centers/kennedy/multimedia/HD-index.html
```

视频文件 sts117.mp4 随本章示例一起提供在 video 文件夹中。从头构建应用时，将视频复制到应用的文件夹中。

### 媒体格式

对于视频，JavaFX 支持 MPEG-4（也称为 MP4）和 Flash Video 格式。我们下载了本示例中使用的视频文件的 Windows WMV 版本，然后通过一个免费的在线视频转换器将其转换为 MP4。4

### ControlsFX 库的 ExceptionDialog

ExceptionDialog 是通过开源项目 ControlsFX 提供的许多额外 JavaFX 控件之一，网址为

```
http://controlsfx.org
```

我们在本应用中使用 ExceptionDialog，以便在媒体播放过程中发生错误时向用户显示一条消息。

您可以从上述网页下载 ControlsFX 的最新版本，然后提取 ZIP 文件的内容。将提取的 ControlsFX JAR 文件（编写本书时名为 controlsfx-8.40.12.jar）放置在项目的文件夹中——JAR 文件是类似于 ZIP 文件的压缩存档，但包含 Java 类文件及其相应资源。我们已将 JAR 文件的副本包含在最终示例中。

### 使用 ControlsFX 编译和运行应用

要编译此应用，必须将 JAR 文件指定为应用类路径的一部分。为此，请使用 javac 命令的 -classpath 选项，如下所示：

```
javac -classpath ;controlsfx-8.40.12.jar *.java
```

同样，要运行应用，请使用 java 命令的 -cp 选项，如下所示：

```
java -cp .;controlsfx-8.40.12.jar VideoPlayer
```

在上述命令中，Linux 和 macOS 用户应使用冒号 (:) 而不是分号 (;)。每个命令中的类路径指定包含应用文件的当前文件夹——这由点 (.) 表示——以及包含 ControlsFX 类（包括 ExceptionDialog）的 JAR 文件的名称。

## 22.6.1 VideoPlayer GUI

图 22.8 显示了完成的 VideoPlayer.fxml 文件以及最终运行的 VideoPlayer 应用的两个示例屏幕截图。GUI 的布局是一个 BorderPane，包含

- 一个 MediaView（位于 Scene Builder 库的 Controls 部分），其 fx:id 为 mediaView，以及
- 一个 ToolBar（位于 Scene Builder 库的 Containers 部分），包含一个具有 fx:id playPauseButton 和文本 "Play" 的 Button。当按下 Button 时，控制器方法 playPauseButtonPressed 会做出响应。

我们将 MediaView 放置在 BorderPane 的中心区域（第 25–27 行），以便它占据 BorderPane 中的所有可用空间，并将 ToolBar 放置在 BorderPane 的底部区域（第 15–24 行）。默认情况下，当您将 ToolBar 拖动到布局上时，Scene Builder 会向 ToolBar 添加一个 Button。然后，您可以根据需要向 ToolBar 添加其他控件。我们将控制器类设置为 VideoPlayerController。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Fig. 22.8: VideoPlayer.fxml -->
<!-- VideoPlayer GUI with a MediaView and a Button -->
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.ToolBar?>
<?import javafx.scene.layout.BorderPane?>
<?import javafx.scene.media.MediaView?>
<BorderPane prefHeight="400.0" prefWidth="600.0"
style="-fx-background-color: black;"
xmlns="http://javafx.com/javafx/8.0.60"
xmlns:fx="http://javafx.com/fxml/1" 
fx:controller="VideoPlayerController">
<bottom>
<ToolBar prefHeight="40.0" prefWidth="200.0"
BorderPane.alignment="CENTER">
<items>
Button fx:id="playPauseButton"
onAction="playPauseButtonPressed" prefHeight="25.0"
prefWidth="60.0" text="Play" />
</items>
</ToolBar>
</bottom>
<center>
<MediaView fx:id="mediaView" BorderPane.alignment="CENTER" />
</center>
</BorderPane>
```

![](img/4280821619cd5e3c795c4b5e26f298e0_975_0.png)

图 22.8 | 带有 MediaView 和 Button 的 VideoPlayer GUI。视频由 NASA 提供——有关使用指南，请参见 http://www.nasa.gov/multimedia/guidelines/。（第 1 部分，共 2 部分。）
