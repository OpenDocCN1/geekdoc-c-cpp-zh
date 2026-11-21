

```xml
xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
Background="{DynamicResource VsBrush.Window}"
Foreground="{DynamicResource VsBrush.WindowText}"
mc:Ignorable="d"
d:DesignHeight="350" d:DesignWidth="300"
Name="MyToolWindow">
<Grid>
<StackPanel Orientation="Vertical">
<TextBlock Margin="10"
HorizontalAlignment="Center">
Color Selector Tool Window</TextBlock>
<Image Name="ImagePalette" Source="color-spectrum.jpg"
Margin="10"
MouseMove="ImagePalette_MouseMove"
MouseDown="ImagePalette_MouseDown" />
<TextBlock Name="TextBlockRGB"
HorizontalAlignment="Center"
Margin="10">(R, G, B values)</TextBlock>
<Border Name="BorderSelectedColor"
Height="25"
Margin="10,0,10,10"
Background="Transparent" />
<TextBlock Name="TextBlockCode"
HorizontalAlignment="Center"
Margin="10">(code goes here)</TextBlock>
</StackPanel>
</Grid>
</UserControl>
```

## LISTING 15.6 用户控件代码隐藏 (C#)

单击此处查看代码图像

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;

namespace VisualStudioUnleashed.ColorSelector
{
    /// <summary>
    // Interaction logic for MyControl.xaml
    /// </summary>
    public partial class MyControl : UserControl
    {
        public MyControl()
        {
            InitializeComponent();
        }

        [System.Diagnostics.CodeAnalysis.SuppressMessage("CA1300:SpecifyMessageBoxOptions")]
        private Color GetPointColor()
        {
            // Retrieve the coordinate of the mouse position in relation to the window.
            Point point = Mouse.GetPosition(this);

            // Use RenderTargetBitmap to get the visual, in case the image has been transformed.
            var renderTargetBitmap =
                new RenderTargetBitmap((int)this.ActualWidth,
                (int)this.ActualHeight,
                96, 96, PixelFormats.Default);
            renderTargetBitmap.Render(this);

            // Make sure that the point is within the dimensions of the image.
            if ((point.X <= renderTargetBitmap.PixelWidth)
                && (point.Y <= renderTargetBitmap.PixelHeight))
            {
                // Create a cropped image at the supplied point coordinates.
                var croppedBitmap =
                    new CroppedBitmap(renderTargetBitmap,
                    new Int32Rect((int)point.X,
                    (int)point.Y, 1, 1));

                // Copy the sampled pixel to a byte array.
                var pixels = new byte[4];
                croppedBitmap.CopyPixels(pixels, 4, 0);

                // Assign the sampled color to a SolidColorBrush and return as conversion.
                Color SelectedColor =
                    Color.FromRgb(pixels[2],
                    pixels[1], pixels[0]);
                return SelectedColor;
            }
            else
            {
                return Colors.Black;
            }
        }

        private void ImagePalette_MouseMove(object sender, MouseEventArgs e)
        {
            // Get the color under the current pointer position
            UIElement SelectedObject = e.Source as UIElement;
            Color color = GetPointColor();
            DisplayColor(color);
            DisplayCode(color, false);
        }

        /// <summary>
        /// Given a Color struct, update the UI controls to show the RGB values, and repeat the selected color within the BorderSelectedColor control.
        /// </summary>
        /// <param name="color">The current color under the mouse cursor.</param>
        private void DisplayColor(Color color)
        {
            // Set the border color to match the selected color
            SolidColorBrush brush = new SolidColorBrush(color);
            BorderSelectedColor.Background = brush;

            // Display the RGB values
            string rgb = color.R.ToString() + ", " + color.G.ToString() + ", " + color.B.ToString();
            TextBlockRGB.Text = rgb;
        }

        /// <summary>
        // Display the VB or C# code to implement the provided color
        // </summary>
        // <param name="color">The color to implement</param>
        // <param name="isVB">True to generate VB; false for C#</param>
        private void DisplayCode(Color color, bool isVB)
        {
            string code = "";
            if (isVB)
            {
                code = "Dim color As Color = ";
            }
            else
            {
                code = "Color color = ";
            }

            code = code + @"Color.FromArgb(" + color.R.ToString() + ", " + color.G.ToString() + ", " + color.B.ToString() + ");";

            _code = code;
            TextBlockCode.Text = _code;
        }

        private void ImagePalette_MouseDown(object sender, MouseButtonEventArgs e)
        {
            // On mouse click within the palette, copy the Color code to the Clipboard
            Clipboard.Clear();
            Clipboard.SetText(TextBlockCode.Text);
        }
    }
}
```

## 注意

如果你之前编写过 Visual Studio 加载项，将其转换为包扩展是一个相对简单的过程。在 MSDN 上搜索标题为“将加载项转换为 VSPackage 扩展”的文章。

## 摘要

本章介绍了如何利用 Visual Studio 扩展的功能来为 Visual Studio 的功能添加新特性。

你探索了自定义命令项目项以及如何使用该项目项快速轻松地定义新菜单命令。

你还了解了如何使用 XAML UI 技术从头开始创建完全自定义的用户控件，并将该控件作为由 Visual Studio 托管的工具窗口公开。

在下一章中，我们将探讨使用相同的 VSIX 项目技术与代码编辑器以及一种称为 Managed Extensibility Framework 的技术来扩展 Visual Studio 的另一种方式。

## 第 16 章. 扩展代码编辑器

- 可扩展性问题
- MEF 架构
- Visual Studio 编辑器和 MEF
- 创建你自己的基于 MEF 的编辑器扩展

在前一章中，你已经了解到 Visual Studio 扩展 (VSIX) 项目提供了一种简单的方法，通过自定义命令、自定义工具窗口以及与 Visual Studio 外壳广泛而深入的集成点来扩展 IDE 的功能。使用 VSIX 项目还有另一组可用选项，用于针对代码编辑器的自定义和扩展。这些项目项利用一种称为 Managed Extensibility Framework (MEF) 的技术。

MEF 实际上是一种通用架构模式、应用程序编程接口 (API) 和 .NET 类库，用于为任何 .NET 应用程序实现轻松的“插件”扩展。Visual Studio 允许在代码编辑器中使用基于 MEF 的扩展，并且随着时间的推移，可能会在整个 IDE 中更广泛地采用 MEF。

本章介绍了 Microsoft 的 MEF 以及如何将该框架应用于扩展 Visual Studio 代码编辑器。

## 可扩展性问题

在深入了解 MEF 的架构和代码级细节之前，有必要了解 MEF 试图回答的问题或疑问。简单来说，这个问题就是：开发人员如何允许其他人轻松扩展他们的应用程序，或者反过来，开发人员如何以简单的方式扩展现有应用程序？

在这个领域需要克服各种障碍。例如，应用程序如何既可以扩展，又能关闭其核心功能，防止其被违背设计者意图地篡改？开发人员真正追求的是一个一致的解决方案，它能够创建动态应用程序，从而使其他开发人员能够使用众所周知且被理解的机制来扩展这些动态应用程序。

## 创建动态应用程序

在 MEF 出现之前，创建所谓的开放式 .NET 应用程序（即允许其他人贡献代码并修改或添加其功能的应用程序）所需的工作远非易事。这里的主要问题是发现和实例化。“宿主”应用程序（支持扩展的应用程序）需要有一种标准方式来识别和验证用于扩展宿主的代码。并且需要一种运行时激活方法：插件代码如何执行，插件可以影响宿主应用程序的哪些部分？

