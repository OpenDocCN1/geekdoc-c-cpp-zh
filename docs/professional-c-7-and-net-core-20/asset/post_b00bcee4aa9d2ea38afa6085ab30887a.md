
to close the figure. Figure 35-4 shows the result. The path markup syntax allows more commands such as horizontal lines (H), vertical lines (V), cubic Bézier curves (C), quadratic Bézier curves (Q), smooth cubic Bézier curves (S), smooth quadratic Bézier curves (T), and elliptical arcs (A) (code file Geometries/MainPage.xaml):

```xml
<Path Canvas.Left="0" Canvas.Top="200" Fill="Yellow" Stroke="Blue"
StrokeThickness="22.5"
Data="M 120 5.0 L 128.0 80 220.50 L 160 130 L 190 220 L 100,150
L 80 230 L 60,140 10,110 170,80 8 Z" StrokeLineJoin="Round"/>
</Path>
```

## TRANSFORMATION

Because XAML is vector based, you can resize every element. In the next example, the vector-based graphics are now scaled, rotated, and skewed. Hit testing (for example, with mouse moves and mouse clicks) still works but without the need for manual position calculation.

Figure 35-5 shows a rectangle in several different formats. All the rectangles are positioned within a StackPanel element with horizontal orientation to have the rectangles one beside the other. The first rectangle has its original size and layout. The second one is resized, the third one moved, the fourth rotated, the fifth skewed, the sixth transforming using a transformation group, and the seventh transformed using a matrix. The following sections get into the code samples of all these options.

![](img/f39ef1cbdb002552be11a83e02969baf_1270_0.png)

FIGURE 35-5

### Scaling

Adding the ScaleTransform element to the RenderTransform property of the Rectangle element, as shown here, resizes the content of the complete rectangle by 0.5 in the x axis and 0.4 in the y axis (code file Transformations/MainPage.xaml):

```xml
<Rectangle Width="120" Height="60" Fill="Red" Margin="20">
<Rectangle.RenderTransform>
<ScaleTransform ScaleX="0.5" ScaleY="0.4" />
</Rectangle.RenderTransform>
</Rectangle>
```

You can do more than transform simple shapes like rectangles; you can transform any XAML element as XAML defines vector graphics. In the following code, the Canvas element with the face shown earlier is put into a user control named SmilingFace, and this user control is shown first without transformation and then resized. You can see the result in Figure 35-6.

![](img/f39ef1cbdb002552be11a83e02969baf_1270_1.png)

FIGURE 35-6

```xml
<local:SmilingFace />
<local:SmilingFace.RenderTransform>
<ScaleTransform ScaleX="1.6" ScaleY="0.8" CenterY="180" />
</local:SmilingFace>
```

### Translating

For moving an element in x or y direction, you can use TranslateTransform. In the following snippet, the element moves to the left by assigning -90 to X, and in the direction to the bottom by assigning 20 to Y (code file Transformations/MainPage.xaml):

```xml
<Rectangle Width="120" Height="60" Fill="Green" Margin="20">
    <Rectangle.RenderTransform>
        <TranslateTransform X="-90" Y="20" />
    </Rectangle.RenderTransform>
</Rectangle>
```

### Rotating

You can rotate an element by using RotateTransform. With RotateTransform, you set the angle of the rotation and the center of the rotation with CenterX and CenterY (code file Transformations/MainPage.xaml):

```xml
<Rectangle Width="120" Height="60" Fill="Orange" Margin="20">
    <Rectangle.RenderTransform>
        <RotateTransform Angle="45" CenterX="10" CenterY="-80" />
    </Rectangle.RenderTransform>
</Rectangle>
```

### Skewing

For skewing, you can use the SkewTransform element. With skewing you can assign angles for the x and y axes (code file Transformations/MainPage.xaml):

```xml
<Rectangle Width="120" Height="60" Fill="LightBlue" Margin="20">
    <Rectangle.RenderTransform>
        <SkewTransform AngleX="20" AngleY="30" CenterX="40" CenterY="390" />
    </Rectangle.RenderTransform>
</Rectangle>
```

### Transforming with Groups and Composite Transforms

An easy way to do multiple transformations at once is by using the CompositeTransform and TransformationGroup elements. The TransformationGroup element can have SkewTransform, RotateTransform, TranslateTransform, and ScaleTransform as its children (code file Transformations/MainPage.xaml):

```xml
<Rectangle Width="120" Height="60" Fill="LightGreen" Margin="20">
    <Rectangle.RenderTransform>
        <TransformGroup>
            <SkewTransform AngleX="45" AngleY="20" CenterX="-390" CenterY="40" />
            <RotateTransform Angle="90" />
            <ScaleTransform ScaleX="0.5" ScaleY="1.2" />
        </TransformGroup>
    </Rectangle.RenderTransform>
</Rectangle>
```

To rotate and skew together, it is possible to define a TransformGroup that contains both RotateTransform and SkewTransform. The class CompositeTransform defines properties to do multiple transformations at once—for example, ScaleX and ScaleY for scaling as well as TranslateX and TranslateY for moving an element. You can also define a MatrixTransform whereby the Matrix element specifies the properties M11 and M12 for stretching and M21 and M22 for skewing, as shown in the next section.

### Transforming Using a Matrix

Another option for defining multiple transformations at once is to specify a matrix. Here, you use MatrixTransform. MatrixTransform defines a Matrix property that has six values. Setting the values 1, 0, 0, 1, 0, 0 doesn’t change the element. With the values 0.5, 1.4, 0.4, 0.5, -200, and 0, the element is resized, skewed, and translated (code file Transformations/MainPage.xaml):

```xml
<Rectangle Width="120" Height="60" Fill="Gold" Margin="20">
    <Rectangle.RenderTransform>
        <MatrixTransform Matrix="0.5, 1.4, 0.4, 0.5, -200, 0" />
    </Rectangle.RenderTransform>
</Rectangle>
```

The class MatrixTransform defines the public fields M11, M12, M21, M22, OffsetX, and OffsetY that are set in that order if a string is assigned to the Matrix property. MatrixTransform implements an affine transformation, so only six of the nine matrix members need to be specified. The remaining matrix members have fixed values 0, 0, and 1. The M11 and M22 fields have a default value 1 and are used to scale in x and y direction. M12 and M21 have a default value 0 and are used to skew the control. OffsetX and OffsetY have a default value 0 and are used to move the control.

## BRUSHES

This section demonstrates how to use XAML’s brushes for drawing backgrounds and foregrounds. In this section, you learn about using solid color and linear gradient colors with brushes, you draw images with brushes, and you use the new AcrylicBrush and RevealBrush.

### SolidColorBrush

The first button shown in Figure 35-7 uses the SolidColorBrush, which, as the name suggests, uses a solid color. The complete area is drawn with the same color.

You can define a solid color just by setting the Background attribute to a string that defines a solid color. The string is converted to a SolidColorBrush element with the help of the BrushValueSerializer (code file Brushes/MainPage.xaml):

```xml
<Button Background="#FF9C659C">Solid Color</Button>
```

Of course, you will get the same effect by setting the Background child element and adding a SolidColorBrush element as its content. The first button in the application uses a hexadecimal value for the solid background color (code file Brushes/MainPage.xaml):

```xml
<Button Content="Solid Color 2">
    <Button.Background>
        <SolidColorBrush Color="#FF9C659C" />
    </Button.Background>
</Button>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1272_0.png)

### LinearGradientBrush

For a smooth color change, you can use the LinearGradientBrush, as the button in Figure 35-8 shows. This brush defines the StartPoint and EndPoint properties. With this, you can assign two-dimensional coordinates for the linear gradient. The default gradient is diagonal linear

![](img/f39ef1cbdb002552be11a83e02969baf_1272_1.png)

from 0, 0 to 1, 1. By defining different values, the gradient can take different directions. For example, with a StartPoint of 0, 0 and an EndPoint of 0, 1, you get a vertical gradient. The StartPoint and EndPoint value of 1, 0 creates a horizontal gradient.

With the content of this brush, you can define the color values at the specified offsets with the GradientStop element. Between the stops, the colors are smoothed (code file Brushes/MainPage.xaml):

```xml
<Button Content="Linear Gradient Brush">
    <Button.Background>
        <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
            <GradientStop Offset="0.0" Color="LightGreen" />
            <GradientStop Offset="0.4" Color="Green" />
            <GradientStop Offset="1.0" Color="DarkGreen" />
        </LinearGradientBrush>
    </Button.Background>
</Button>
```

### ImageBrush

To load an image into a brush, you can use the ImageBrush element. With this element, the image defined by the ImageSource property is displayed. The image can be accessed from the file system or from a resource within the assembly. In the code example, the image is added from the file system (code file Brushes/MainPage.xaml):

```xml
<Button Content="Image Brush" FontWeight="ExtraBold" FontSize="28"
    RenderTransformOrigin="0.5,0.5" >
    <Button.Background>
        <ImageBrush ImageSource="msbuild.png" Opacity="0.5" />
    </Button.Background>
</Button>
```

When you run the application, you can see a button as shown in Figure 35-9.

![](img/f39ef1cbdb002552be11a83e02969baf_1273_0.png)

FIGURE 35-9

### AcrylicBrush

A new brush available with Windows 10 build 16299 is the AcrylicBrush. This brush is part of the new Fluent Design. The AcrylicBrush allows a transparency effect that lets other elements of the app or the host shine through.

An application that ships as part of Windows 10 is the Calculator. The Calculator has some slight transparency that lets other applications or the wallpaper image shine through to the app (see Figure 35-10). This effect isn’t applied to the main number buttons in the calculator, but the other elements of the calculator let the light of the background shine through.

You assign AcrylicBrush to the Background property of the Button. The value for the TintOpacity is taken from the value of a slider. This allows to see the different effects of this brush based on the opacity when you move the slider in the app. The TintColor property specifies the main color of the brush. With the BackgroundSource property, you can select between HostBackdrop or Backdrop. When you use Backdrop, the colors from the app itself shines through. This is known as in-app acrylic. Elements that are overlaid from the controls using the brush shine through. With HostBackdrop, the colors from below the application are taken; this is background acrylic. Because acrylic UI effects require GPU power, this feature can shorten battery life. AcrylicBrush uses the solid color defined by the FallbackColor property when the system runs low on power. You also can configure the property AlwaysUseFallback to always use the
