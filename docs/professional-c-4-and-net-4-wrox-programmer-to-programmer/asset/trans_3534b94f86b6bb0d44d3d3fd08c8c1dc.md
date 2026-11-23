


<BitmapImage
    UriSource="Images/Playing.jpg" />
    <DiscreteObjectKeyFrame
    <DiscreteObjectKeyFrame.Value>
    <ObjectAnimationUsingKeyFrames
    <ColorAnimation To="Red"
    Storyboard.TargetProperty="(SolidColorBrush.Color)"
    Storyboard.TargetName="brush1" Duration="0:0:5" />
    </VisualState>
    <VisualState Name="Crying">
    <ObjectAnimationUsingKeyFrames Duration="0">
    <ObjectAnimationUsingKeyFrames>
    Storyboard.TargetProperty="(Image.Source)"
    Storyboard.TargetName="image1">
    <DiscreteObjectKeyFrame
    <DiscreteObjectKeyFrame.Value>
    <BitmapImage UriSource="Images/Crying.jpg" />
    </DiscreteObjectKeyFrame.Value>
    </DiscreteObjectKeyFrame>
    </ObjectAnimationUsingKeyFrames>
    <ColorAnimation To="LightBlue"
    Storyboard.TargetProperty="(SolidColorBrush.Color)"
    Storyboard.TargetName="brush1" Duration="0:0:5" />
    </VisualState>
    <VisualStateGroup.Transitions>
    <VisualTransition To="Sleeping">
    <Storyboard>
    <DoubleAnimation By="50" AutoReverse="True"
    Storyboard.TargetProperty="Width"
    Storyboard.TargetName="button1"
    Duration="0:0:1.2" />
    <DoubleAnimation.EasingFunction>
    <DoubleAnimation.EasingFunction>
    </DoubleAnimation>
    </Storyboard>
    </VisualTransition>
    <VisualTransition To="Crying">
    <Storyboard>
    <ThicknessAnimation Duration="0:0:0.2" By="100,100"
    AutoReverse="True"
    Storyboard.TargetProperty=
    "(Border.BorderThickness)"
    Storyboard.TargetName="border1" />
    </Storyboard>
    </VisualTransition>
    <VisualTransition To="Playing">
    <Storyboard>
    <DoubleAnimation By="50" AutoReverse="True"
    Storyboard.TargetProperty="Width"
    Storyboard.TargetName="button1"
    Duration="0:0:1.2" />
    <DoubleAnimation.EasingFunction>
    <ElasticEase />
    <DoubleAnimation.EasingFunction>
    </DoubleAnimation>
    </Storyboard>
    </VisualTransition>
</VisualTransition>

```xml
</VisualStateGroup.Transitions>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
<Border x:Name="border1" BorderThickness="12">
<Border.BorderBrush>
<SolidColorBrush x:Name="brush1" Color="White" />
</Border.BorderBrush>
<Image x:Name="image1" />
</Border>
</Grid>
</DockPanel>
</Window>
```

代码片段 VisualStateDemo/MainWindow.xaml

```csharp
private void OnSleeping(object sender, RoutedEventArgs e)
{
    VisualStateManager.GoToElementState(button1, "Sleeping", true);
}

private void OnPlaying(object sender, RoutedEventArgs e)
{
    VisualStateManager.GoToElementState(button1, "Playing", true);
}

private void OnCrying(object sender, RoutedEventArgs e)
{
    VisualStateManager.GoToElementState(button1, "Crying", true);
}
```

代码片段 VisualStateDemo/MainWindow.xaml.cs

运行应用程序后，您可以看到如图 35-34 所示的状态更改。

![](img/70ec1e507fa16a933b9a183760a019c9_1090_0.png)

图 35-34

## 3-D

本章的最后一部分将向您介绍 WPF 的 3-D 功能。在这里，您将找到入门所需的信息。

> WPF 中 3-D 的命名空间是 System.Windows.Media.Media3D。

要理解 WPF 中的 3-D，了解坐标系之间的差异很重要。图 35-35 显示了 WPF 3-D 坐标系。原点位于中心。x 轴向右为正值，向左为负值。y 轴是垂直的，向上为正值，向下为负值。z 轴定义了朝向观看者的方向为正值。要理解 WPF 中的 3-D，需要知道的最重要概念是模型、相机和灯光。模型定义了使用三角形显示的内容。相机定义了观察模型的位置和方式，没有灯光模型就是黑暗的。灯光定义了完整场景的照明方式。本部分介绍了如何在 WPF 中定义模型、相机和灯光，以及在此处可用的不同选项。此外，您还将了解如何对场景进行动画制作。

![](img/70ec1e507fa16a933b9a183760a019c9_1091_0.png)

图 35-35

### 模型

本节创建一个具有书籍 3-D 外观的模型。3-D 模型由三角形组成，因此最简单的模型只是一个三角形。更复杂的模型由多个三角形组成。矩形可以由两个三角形组成。球体由大量三角形组成。使用的三角形越多，球体就越圆。

对于书籍模型，每个面都是一个矩形，可以仅由两个三角形组成。但是，因为封面有三种不同的材质，所以使用了六个三角形。

三角形由 MeshGeometry3D 的 Positions 属性定义。这里只是书籍正面的一部分。MeshGeometry3D 定义了两个三角形。您可以数出五个点的坐标，因为第一个三角形的第三个点也是第二个三角形的第一个点。这样做可以优化以减小模型大小。所有点都使用相同的 z 坐标 0，以及 x/y 坐标 0 0、10 0、10 10 和 0 10。TriangleIndices 属性指示位置的顺序。第一个三角形按顺时针方向定义，第二个三角形按逆时针方向定义。使用此属性，您可以定义三角形的哪一面是可见的。三角形的一侧显示使用 GeometryModel3D 类的 Material 属性定义的颜色，另一侧显示 BackMaterial 属性。

3-D 的呈现表面是 ModelVisual3D，它如下所示包围模型：

```
<ModelVisual3D>
  <ModelVisual3D.Content>
    <Model3DGroup>
      <!-- front -->
      <GeometryModel3D>
        <GeometryModel3D.Geometry>
          <MeshGeometry3D
            Positions="0 0 0, 10 0 0, 10 10 0, 0 10 0, 10 0 0"
            Positions="0 0 0, 10 0 0, 10 10 0, 0 10 0"
            TriangleIndices="0, 1, 2, 2, 4, 3"
            />
        </GeometryModel3D.Geometry>
      </GeometryModel3D>
    </Model3DGroup>
  </ModelVisual3D.Content>
</ModelVisual3D>
```

代码片段 3DDemo/MainWindow.xaml

GeometryModel3D 的 Material 属性定义模型使用的材质。根据视角，Material 或 BackMaterial 属性很重要。

WPF 提供不同的材质类型：DiffuseMaterial、EmissiveMaterial 和 SpecularMaterial。材质将与用于照亮场景的灯光一起影响模型的外观。EmissiveMaterial 以及应用于材质画笔的颜色是定义用于显示模型的光照计算的一部分。当出现镜面高光反射时，SpecularMaterial 会添加带光照的高光反射。示例代码使用 DiffuseMaterial 并引用名为 mainCover 的资源中的画笔：

```
<GeometryModel3D.Material>
    <DiffuseMaterial Brush="{StaticResource mainCover}" />
    </GeometryModel3D.Material>
</GeometryModel3D>
```

主封面的画笔是 VisualBrush。VisualBrush 具有一个包含由两个 Label 元素组成的 Grid 的 Border。一个 Label 元素定义文本 Professional C# 4 并写入封面：

```
<VisualBrush x:Key="mainCover">
    <VisualBrush.Visual>
        <Border Background="Red">
            <Grid>
                <Grid.RowDefinitions>
                    <RowDefinition Height="30*" />
                    <RowDefinition Height="*" />
                </Grid.RowDefinitions>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*" />
                </Grid.ColumnDefinitions>
                <Label Grid.Row="0" HorizontalAlignment="Center">
                    Professional C# 4</Label>
            </Grid>
        </Border>
    </VisualBrush.Visual>
</VisualBrush>
```

因为画笔由 2-D 坐标系定义，而模型具有 3-D 坐标系，因此需要在两者之间进行转换。此转换由 MeshGeometry3D 的 TextureCoordinates 属性完成。TextureCoordinates 指定三角形的每个点，并显示它如何映射到 2-D。第一个点 0 0 映射到 0, 1，第二个点 10 0 0 映射到 0 1，依此类推。请注意，y 在 3-D 和 2-D 坐标系中方向不同。图 35-36 显示了 2-D 的坐标系：

```
<MeshGeometry3D
    Positions="0 0, 0 10, 0 0 0, 0 10 0, 10 10 0, 10 0 0"
    TriangleIndices="0, 1, 2, 2, 4, 3"
    TextureCoordinates="0 1, 1 1, 0 0, 1 0, 1 1"
/>
```

![](img/70ec1e507fa16a933b9a183760a019c9_1092_0.png)
