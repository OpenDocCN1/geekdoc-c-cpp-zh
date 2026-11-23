

```xml
<ContentPresenter Name="GelButtonContent" VerticalAlignment="Center"
    HorizontalAlignment="Center"
    Content="{TemplateBinding Content}" />
<VisualStateManager.VisualStateGroups>
<VisualStateGroup Name="CommonStates">
<!-- ... -->
<VisualStateGroup.Transitions>
<VisualTransition GeneratedDuration="0:0:0.2" >
<VisualTransition.GeneratedEasingFunction>
<QuadraticEase EasingMode="EaseOut" />
</VisualTransition.GeneratedEasingFunction>
<Storyboard>
<DoubleAnimation Storyboard.TargetProperty="(Shape.StrokeThickness)"
    Storyboard.TargetName="GelBackground" />
</Storyboard>
</VisualTransition>
</VisualStateGroup.Transitions>
</VisualStateGroup>
<VisualStateGroup Name="FocusedStates">
<VisualState Name="Focused" />
<VisualState Name="Unfocused" />
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

> 注意 使用自定义状态，您可以使用 VisualStateManager 类轻松更改状态，调用方法 GoToElementState。

## 三维（3-D）

本章的最后一部分介绍了 WPF 的 3-D 功能。在这里，您将找到入门所需的信息。

> 注意 WPF 中 3-D 的命名空间是 System.Windows.Media.Media3D。

要理解 WPF 中的 3-D，了解坐标系之间的差异很重要。图 35-34 显示了 WPF 3-D 坐标系。原点位于中心。x 轴向右为正值，向左为负值。y 轴是垂直的，向上为正值，向下为负值。z 轴定义了朝向场景观察者的方向为正值。

要理解 WPF 中的 3-D，最重要的概念是模型、相机和灯光。模型使用三角形定义显示的内容。相机定义观察模型的位置和方式，没有光线模型就是暗的。灯光定义完整场景的照明方式。以下部分详细介绍如何使用 WPF 定义模型、相机和灯光，以及可用的不同选项。还介绍了如何对场景进行动画制作。

## 模型

本节创建一个具有书籍 3-D 外观的模型。3-D 模型由三角形组成，因此最简单的模型只是一个三角形。更复杂的模型由多个三角形组成。矩形可以由两个三角形组成，球体由若干个三角形组成。使用的三角形越多，球体越圆润。

对于球体模型，每个面都是矩形，可以仅由两个三角形组成。但是，由于封面有三种不同的材质，因此使用了六个三角形。

三角形由 MeshGeometry3D 的 Positions 属性定义。此示例仅使用书籍正面的一部分。MeshGeometry3D 定义两个三角形。您可以为 Positions 属性计算五个坐标。MeshGeometry3D 定义第二个三角形的第一个点。这样做是为了优化，以减小模型的大小。

![](img/9fdff676649c44eb6299d9627f96c2c3_1158_0.png)

图 35-34

所有点使用相同的 z 坐标 0，以及 x/y 坐标 0 0、10 0、10 10 和 10 0。TriangleIndices 属性指示位置的顺序。第一个三角形按顺时针方向定义，第二个三角形按逆时针方向定义。使用此属性可定义三角形的哪一侧可见。三角形的一侧显示 GeometryModel3D 类 Material 属性定义的颜色，另一侧显示 BackMaterial 属性。

3-D 的渲染表面是 ModelVisual3D，它如图所示包围了模型（代码文件 3D Demo/MainWindow.xaml）：

```
<ModelVisual3D>
<ModelVisual3D.Content>
<Model3DGroup>
<!-- front -->
<GeometryModel3D>
<GeometryModel3D.Geometry>
<MeshGeometry3D
Positions="0 0, 10 0, 10 10, 0 0 10 10 0, 10 10 0, 10 0 0"
TriangleIndices="0, 1, 2, 2, 4, 3" />
</GeometryModel3D.Geometry>
</GeometryModel3D>
<!-- back -->
</Model3DGroup>
</ModelVisual3D.Content>
</ModelVisual3D>
```

GeometryModel3D 的材质属性定义模型使用的材质。根据视角，Material 或 BackMaterial 属性很重要。

WPF 提供不同的材质类型：DiffuseMaterial、EmissiveMaterial 和 SpecularMaterial。材质连同用于照亮场景的光线共同影响模型的外观。EmissiveMaterial 以及应用于材质画笔的颜色是定义用于显示模型的光线的计算的一部分。当发生高光反射时，SpecularMaterial 会添加带光照的高光反射。示例代码使用 DiffuseMaterial 并引用名为 mainCover 的资源中的画笔：

```
<GeometryModel3D Material="
<DiffuseMaterial Brush="{StaticResource mainCover}" />
</GeometryModel3D.Material>
</GeometryModel3D>
```

主封面的画笔是一个 VisualBrush。VisualBrush 包含一个带有 Grid 的 Border，该 Grid 由两个 Label 元素组成。一个 Label 元素定义文本 "Professional C# 4" 并写入封面：

```
<VisualBrush x:Key="mainCover">
<VisualBrush.Visual>
<Border Background="Red">
<Grid>
<Grid.RowDefinitions>
<RowDefinition Height="30" />
<RowDefinition Height="*" />
<RowDefinition Height="30" />
</Grid.RowDefinitions>
<Label Grid.Row="0" HorizontalAlignment="Center">
Professional C# 4</Label>
<Label Grid.Row="1"></Label>
</Grid>
</Border>
</VisualBrush.Visual>
</VisualBrush>
```

因为画笔由 2-D 坐标系定义，而模型具有 3-D 坐标系，因此需要在两者之间进行转换。此转换由 MeshGeometry3D 的 TextureCoordinates 属性完成。该属性指定三角形的每个点并显示其如何映射到 2-D。第一个点 0 0 映射到 0 1，第二个点 10 0 0 映射到 1 1，依此类推。请注意，y 在 3-D 和 2-D 坐标系中的方向不同。图 35-35 显示了 2-D 的坐标系：

![](img/9fdff676649c44eb6299d9627f96c2c3_1159_0.png)

```
<MeshGeometry3D Positions="0 0 0, 10 0 0, 0 10 0, 10 10 0, 10 0 0"
TriangleIndices="0, 1, 2, 2, 4, 3"
TextureCoordinates="0 1, 1 1, 0 0, 1 0, 1 1" />
```

## 相机

使用 3-D 模型时需要相机才能看到内容。以下示例（代码文件 3DDemo/MainWindow.xaml）使用 PerspectiveCamera，它具有位置和方向。将相机位置向左移动会使模型向右移动，反之亦然。更改相机的 y 位置时，模型看起来会变大或变小。使用此相机，模型越远，看起来越小：

```
<Viewport3D.Camera>
<PerspectiveCamera Position="0,0,25" LookDirection="15,6,-50" />
</Viewport3D.Camera>
```

WPF 还具有 OrthographicCamera，场景中没有地平线，因此元素越远，大小不会改变。使用 MatrixCamera，可以精确指定相机的行为。

## 灯光

未指定任何光源时，场景是暗的。3-D 场景需要光源才能使模型可见。可以使用不同的灯光。AmbientLight 均匀照亮场景。DirectionalLight 是向一个方向发光的灯光，类似于阳光。PointLight 在空间中有一个位置并向所有方向发光。SpotLight 也有一个位置，但使用圆锥进行照明。

```
<ModelVisual3D>
<ModelVisual3D.Content>
<SpotLight Color="White" InnerConeAngle="60" OuterConeAngle="60"
Direction="15,6,-50" Position="0,0.25,0" />
</ModelVisual3D.Content>
</ModelVisual3D>
```

## 旋转

要使模型具有 3-D 外观，它应能够旋转。对于旋转，使用 RotateTransform3D 元素来定义旋转中心和旋转角度：

```
<Model3DGroup.Transform>
<RotateTransform3D CenterX="0" CenterY="0" CenterZ="0">
<RotateTransform3D.Rotation>
<AxisAngleRotation3D x:Name="angle" Axis="-1,-1,-1" Angle="70" />
</RotateTransform3D.Rotation>
</RotateTransform3D>
</Model3DGroup.Transform>
```

要从完成的模型运行旋转，事件触发器会启动动画。动画会连续更改 AxisAngleRotation3D 元素的 Angle 属性：

```
<Window.Triggers>
<EventTrigger RoutedEvent="Window.Loaded">
<BeginStoryboard>
<Storyboard>
<DoubleAnimation From="0" To="360" Duration="0:0:0:10"
Storyboard.TargetName="angle"
Storyboard.TargetProperty="Angle"
Storyboard.Duration="Forever" />
</Storyboard>
</BeginStoryboard>
</EventTrigger>
</Window.Triggers>
```

运行应用程序会产生图 35-36 所示的输出。

![](img/9fdff676649c44eb6299d9627f96c2c3_1160_0.png)

图 35-36

