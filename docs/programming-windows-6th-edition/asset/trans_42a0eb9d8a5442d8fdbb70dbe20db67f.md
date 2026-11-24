

```csharp
if (!this.ShowGridLines)
    return;
```

```csharp
// Vertical grid lines every 1/4"
for (double x = 24; x < grdlinesGrid.ActualWidth; x += 24)
{
    Line line = new Line
    {
        X1 = x,
        Y1 = 0,
        X2 = x,
        Y2 = grdlinesGrid.ActualHeight,
        Stroke = this.Foreground,
        StrokeThickness = x % 96 == 0 ? 1 : 0.5
    };
    grdlinesGrid.Children.Add(line);
}
```

```csharp
// Horizontal grid lines every 1/4"
for (double y = 24; y < grdlinesGrid.ActualHeight; y += 24)
{
    Line line = new Line
    {
        X1 = 0,
        Y1 = y,
        X2 = grdlinesGrid.ActualWidth,
        Y2 = y,
        Stroke = this.Foreground,
        StrokeThickness = y % 96 == 0 ? 1 : 0.5
    };
    grdlinesGrid.Children.Add(line);
}
```

```csharp
void RedrawRuler()
{
    rulerCanvas.Children.Clear();
    if (!this.ShowRuler)
    {
        innerGrid.Margin = new Thickness();
        return;
    }
    innerGrid.Margin = new Thickness(RULER_WIDTH, RULER_WIDTH, 0, 0);

    // Ruler across the top
    for (double x = 0; x < grdlinesGrid.ActualWidth - RULER_WIDTH; x += 12)
    {
        // Numbers every inch
        if (x != 0 && x % 96 == 0)
        {
            TextBlock txtblk = new TextBlock
            {
                Text = (x / 96).ToString("F0"),
                FontSize = RULER_WIDTH - 2
            };
            txtblk.Measure(new Size());
            Canvas.SetLeft(txtblk, RULER_WIDTH + x - txtblk.ActualWidth / 2);
            Canvas.SetTop(txtblk, 0);
            rulerCanvas.Children.Add(txtblk);
        }

        // Tick marks every 1/8"
        else
        {
            Line line = new Line
            {
                X1 = RULER_WIDTH + x,
                Y1 = x % 48 == 0 ? 2 : 4,
                X2 = RULER_WIDTH + x,
                Y2 = x % 48 == 0 ? RULER_WIDTH - 2 : RULER_WIDTH - 4,
                Stroke = this.Foreground,
                StrokeThickness = 1
            };
            rulerCanvas.Children.Add(line);
        }
    }

    // Heavy line underneath the tick marks
    Line topline = new Line
    {
        X1 = RULER_WIDTH - 1,
        Y1 = RULER_WIDTH - 1,
        X2 = rulerCanvas.ActualWidth,
        Y2 = RULER_WIDTH - 1,
        Stroke = this.Foreground,
        StrokeThickness = 2
    };
    rulerCanvas.Children.Add(topline);

    // Ruler down the left side
    for (double y = 0; y < grdlinesGrid.ActualHeight - RULER_WIDTH; y += 12)
    {
        // Numbers every inch
        if (y > 0 && y % 96 == 0)
        {
            TextBlock txtblk = new TextBlock
            {
                Text = (y / 96).ToString("F0"),
                FontSize = RULER_WIDTH - 2,
            };

            txtblk.Measure(new Size());
            Canvas.SetLeft(txtblk, 2);
            Canvas.SetTop(txtblk, RULER_WIDTH + y - txtblk.ActualHeight / 2);
            rulerCanvas.Children.Add(txtblk);
        }

        // Tick marks every 1/8"
        else
        {
            Line line = new Line
            {
                X1 = y % 48 == 0 ? 2 : 4,
                Y1 = RULER_WIDTH + y,
                X2 = y % 48 == 0 ? RULER_WIDTH - 2 : RULER_WIDTH - 4,
                Y2 = RULER_WIDTH + y,
                Stroke = this.Foreground,
                StrokeThickness = 1
            };
            rulerCanvas.Children.Add(line);
        }
    }
    Line leftLine = new Line
    {
        X1 = RULER_WIDTH - 1,
        Y1 = RULER_WIDTH - 1,
        X2 = RULER_WIDTH - 1,
        Y2 = rulerCanvas.ActualHeight,
        Stroke = this.Foreground,
        StrokeThickness = 2
    };
    rulerCanvas.Children.Add(leftLine);
}
```

这两个方法大量使用 Line 元素，该元素在点 (X1, Y1) 和 (X2, Y2) 之间绘制一条直线。此 RedrawRuler 代码还说明了一种获取 TextBlock 呈现大小的技术。

当你创建一个新 TextBlock 时，ActualWidth 和 ActualHeight 属性均为零。这些属性通常在 TextBlock 成为可视化树的一部分并经过布局之前不会被计算。不过，你可以通过调用其 Measure 方法强制 TextBlock 自行计算大小。该方法由 UIElement 定义，是布局系统的重要组成部分。

Measure 方法的参数是一个 Size 值，指示可用于该元素的大小，但为此目的，你可以将大小设置为零：

```csharp
txtBlk.Measure(new Size());
```

如果需要查找自动换行的 TextBlock 的大小，必须向 Size 构造函数提供非零的第一个参数，以便 TextBlock 知道在哪个宽度内换行文本。

调用 Measure 之后，TextBlock 的 ActualWidth 和 ActualHeight 属性即为有效，可用于在 Canvas 中定位 TextBlock。仅在 Canvas 中定位 TextBlock 元素时才需要调用 Canvas.SetLeft 和 Canvas.SetTop 属性。在单单元格 Grid 或 Canvas 中，Line 元素均基于其坐标进行定位。

如你所见，`RulerContainer` 的一个实例被设置为主导 `XamlCruncher` 页面的 `SplitContainer` 的 `Child2` 属性。`Child1` 属性看似是一个 `TextBox`，但实际上是另一个名为 `TabbableTextBox` 的自定义控件的实例，该控件派生自 `TextBox`。

标准 `TextBox` 不响应 Tab 键，而在编辑器中输入 XAML 时，你确实需要制表符。这就是 `TabbableTextBox` 的主要功能，此处完整展示：

项目：XamarinCrunch | 文件：TabbableTextBox.cs

```csharp
using Windows.System;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Input;

namespace XamarinCruncher
{
    public class TabbableTextBox : TextBox
    {
        static TabbableTextBox()
        {
            TabsSpacesProperty = Register("TabSpaces",
                typeof(int), typeof(TabbableTextBox),
                new PropertyMetadata(4));
        }

        public static DependencyProperty TabsSpacesProperty { private set; get; }

        public int TabSpaces
        {
            set { SetValue(TabsSpacesProperty, value); }
            get { return (int)GetValue(TabsSpacesProperty); }
        }

        public bool IsModified { set; get; }

        protected override void OnKeyDown(KeyEventArgs args)
        {
            this.IsModified = true;

            if (args.Key == VirtualKey.Tab)
            {
                int line, col;
                GetPositionFromIndex(this.SelectionStart, out line, out col);
                int insertCount = this.TabSpaces - col % this.TabSpaces;
                this.SelectedText = new string(' ', insertCount);
                this.SelectionStart += insertCount;
                this.SelectionLength = 0;
                args.Handled = true;
                return;
            }

            base.OnKeyDown(args);
        }
    }
}
```

```csharp
public void GetPositionFromIndex(int index, out int line, out int col)
{
    if (index > Text.Length)
    {
        line = col = -1;
        return;
    }

    line = col = 0;
    bool justFoundEol = false;

    for (int i = 0; i < index; i++)
    {
        if (Text[i] == '\r' || Text[i] == '\n')
        {
            if (!justFoundEol)
            {
                line++;
            }

            col = 0;
            justFoundEol = true;
        }
        else
        {
            col++;
            justFoundEol = false;
        }
    }

    return;
}
```

该类拦截 OnKeyDown 方法以判断是否正在按下 Tab 键。如果是，它会向 Text 对象插入空格，使光标移动到 TabSpaces 属性整数倍的文本列。此计算需要知道光标在当前行上的字符位置。为获取此信息，它使用该类中也定义的 GetPositionFromIndex 方法。该方法是公开的，同时也被 XamlCruncher 用于显示光标的当前位置和当前选区（如果有）。

TabbableTextBox 还定义了另一个属性——该属性不由依赖项属性支持。这就是 IsModified，每当发生 KeyDown 事件时，它都会被设置为 true。

与许多处理文档的程序一样，XamlCruncher 会跟踪文本文件自上次保存以来是否已更改。如果用户发起创建新文件或打开现有文件的操作，且当前文档处于已修改状态，程序会询问用户是否要保存该文档。

通常，此逻辑完全在 TextBox 控件之外进行。程序在加载新文件或保存文件时将 IsModified 标志设置为 true，在收到 TextChanged 事件时设置为 false。但是，当以编程方式设置 TextBox 的 Text 属性时，会触发 TextChanged 事件，因此即使 TextBox 正在被设置为新加载的文件，TextChanged 事件也会 is

