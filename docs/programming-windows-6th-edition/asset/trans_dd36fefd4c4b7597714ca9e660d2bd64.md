
用于在属性更改时向 `Binding` 对象发出信号的机制。此通知不会自动发生；必须通过事件实现。

View Model 作为绑定源的标准方式是实现 `System.ComponentModel` 命名空间中定义的 `INotifyPropertyChanged` 接口。此接口的定义异常简单：

```csharp
public interface INotifyPropertyChanged
{
    event PropertyChangedEventHandler PropertyChanged;
}
```

`PropertyChangedEventHandler` 委托与 `PropertyChangedEventArgs` 类相关联，该类定义一个属性：类型为 `string` 的 `PropertyName`。当类实现 `INotifyPropertyChanged` 时，每当其任一属性更改时，都会触发 `PropertyChanged` 事件。

下面是一个实现 `INotifyPropertyChanged` 的类的简单示例。名为 `TotalScore` 的单个属性在属性更改时触发 `PropertyChanged` 事件：

```csharp
public class SimpleViewModel : INotifyPropertyChanged
{
    double totalScore;

    public event PropertyChangedEventHandler PropertyChanged;

    public double TotalScore
    {
        set
        {
            if (totalScore != value)
            {
                totalScore = value;
                if (PropertyChanged != null)
                    PropertyChanged(this, new PropertyChangedEventArgs("TotalScore"));
            }
        }
        get
        {
            return totalScore;
        }
    }
}
```

`TotalScore` 属性由 `totalScore` 字段支持。请注意，`TotalScore` 属性会将传入 `set` 访问器的值与 `totalScore` 字段进行比较，并且仅在属性实际更改时才触发 `PropertyChanged` 事件。不要为了让这些 `set` 访问器稍微短一点而跳过此步骤！该事件名为 `PropertyChanged`，而不是 `PropertySetAndPerhapsChangedOrMaybeNot`。

还要注意，类可以合法地实现 `INotifyPropertyChanged` 但不实际触发任何 PropertyChanged 事件，但这会被视为非常不良的行为。

当类拥有多个属性时，定义一个名为 OnPropertyChanged 的受保护方法并让该方法执行实际的事件触发就开始变得有意义。你也可以自动化此类的一部分，如你不久将看到。

在设计 View 和 View Model 时，有助于开始将控件视为数据类型的可视化表现。View 中的控件绑定到 View Model 中这些类型的属性。例如，Slider 是 double，TextBox 是 string，CheckBox 或 ToggleSwitch 是 bool，一组 RadioButton 控件是枚举。

## ColorScroll 的 View Model

第 5 章中的 ColorScroll 程序展示了如何使用数据绑定从 Slider 的值属性更新 TextBlock。但是，定义基于三个 Slider 值更改颜色的数据绑定却证明要难得多。这到底可能吗？

解决方案是拥有一个专门用于从 Red、Green 和 Blue 属性的值创建 Color 对象的独立类。对这三个属性中的任何一个进行更改都会触发 Color 属性的重新计算。在 XAML 文件中，绑定将 Slider 控件与 Red、Green 和 Blue 属性相连接，并将 SolidColorBrush 与 Color 属性相连接。即使我们不将此类称为 View Model，它也是 View Model。

下面是一个 RgbViewModel 类，它实现了 INotifyPropertyChanged 接口，以便在其 Red、Green、Blue 或 Color 属性更改时触发 PropertyChanged 事件：

项目：ColorScrollWithViewModel | 文件：RgbViewModel.cs

```csharp
using System.ComponentModel; // for INotifyPropertyChanged
using Windows.UI; // for Color

namespace ColorScrollWithViewModel
{
    public class RgbViewModel : INotifyPropertyChanged
    {
        double red, green, blue;
        Color color = Color.FromArgb(255, 0, 0, 0);

        public event PropertyChangedEventHandler PropertyChanged;

        public double Red
        {
            set
            {
                if (red != value)
                {
                    red = value;
                    OnPropertyChanged("Red");
                    Calculate();
                }
            }
            get
            {
                return red;
            }
        }

        public double Green
        {
            set
            {
                if (green != value)
                {
                    green = value;
                    OnPropertyChanged("Green");
                    Calculate();
                }
            }
            get
            {
                return green;
            }
        }

        public double Blue
        {
            set
            {
                if (blue != value)
                {
                    blue = value;
                    OnPropertyChanged("Blue");
                    Calculate();
                }
            }
            get
            {
                return blue;
            }
        }

        public Color Color
        {
            protected set
            {
                if (color != value)
                {
                    color = value;
                    OnPropertyChanged("Color");
                }
            }
            get
            {
                return color;
            }
        }

        void Calculate()
        {
            this.Color = Color.FromArgb(255, (byte)this.Red, (byte)this.Green,
                            (byte)this.Blue);
        }

        protected void OnPropertyChanged(string propertyName)
        {
            if (PropertyChanged != null)
                PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

类底部的 OnPropertyChanged 方法的工作是使用属性名称实际触发 PropertyChanged 事件。

我将 Red、Green 和 Blue 属性定义为 double 以便于数据绑定。这些属性基本上是 View Model 的输入，它们可能来自 Slider 等控件，因此 double 类型是最通用的。

Red、Green 和 Blue 属性的每个 set 访问器都会触发一个 PropertyChanged 事件，然后调用 Calculate，该方法设置一个新的 Color 值，从而为 Color 属性触发另一个 PropertyChanged 事件。Color 属性本身有一个受保护的 set 访问器，表明此类不是设计用于从新的 Color 值计算 Red、Green 和 Blue 值。（我将在稍后讨论此问题。）

RgbViewModel 类是 ColorScrollWithViewModel 项目的一部分。BlankPage.xaml 文件在其 Resources 部分中实例化 RgbViewModel。

项目：ColorScrollWithViewModel | 文件：BlankPage.xaml（摘录）

```xml
<Page.Resources>
<local:RgbViewModel x:Key="rgbViewModel" />
...
</Page.Resources>
```

请注意 local 命名空间前缀。

将 View Model 定义为资源是 XAML 文件访问对象的两种基本方式之一。如第 2 章“XAML 语法”中所示，包含在 Resources 部分中的类仅实例化一次，并由所有 StaticResource 引用共享。这种行为对于此类应用程序至关重要，其中所有绑定都需要引用同一个对象。

每个 Slider 控件都类似。这里只显示一个：

项目：ColorScrollWithViewModel | 文件：BlankPage.xaml（摘录）

```xml
<!-- Red -->
<TextBlock Text="Red"
    Grid.Column="0"
    Grid.Row="0"
    Foreground="Red" />
<Slider Grid.Column="0"
        Grid.Row="1"
        Value="{Binding Source={StaticResource rgbViewModel},
            Path=Red,
            Mode=TwoWay}"
        ThumbToolTipValueConverter="{StaticResource hexConverter}"
        Orientation="Vertical"
        Foreground="Red" />
<TextBlock Text="{Binding Source={StaticResource rgbViewModel},
        Path=Red,
        Converter={StaticResource hexConverter}}"
        Grid.Column="0"
        Grid.Row="2"
        Foreground="Red" />
```

请注意，Slider 元素不再具有 Name 属性，因为 XAML 文件中的其他元素不引用此元素，代码隐藏文件也不引用。没有 ValueChanged 事件处理程序，因为也不需要。代码隐藏文件除了调用 InitializeComponent 之外不包含任何内容。

请仔细注意 Slider 上的绑定。

```xml
<Slider
    Value="{Binding Source={StaticResource rgbViewModel},
        Path=Red,
        Mode=TwoWay}" ... />
```

此绑定稍长，因此我将其分成了三行。它不指定 ElementName，因为它不引用 XAML 文件中的另一个元素。相反，它引用的是作为 XAML 资源实例化的对象，因此必须将 Source 与 StaticResource 一起使用。此绑定的语法暗示绑定目标是 Slider 的 Value 属性，而绑定源是 RgbViewModel 实例的 Red 属性。

RgbViewModel 必须是绑定源而不是绑定目标。它不能是绑定目标，因为它没有依赖属性。尽管语法暗示 Value 是绑定目标，但实际上我们希望 Slider 向 Red 属性提供值。因此，Binding 的 Mode 属性必须设置为 TwoWay，这意味着更新的源值会导致目标属性更改（正常情况），并且更新的目标值会导致源属性更改（这实际上是这里的基本传输）。

默认 Mode 设置是 OneWay。唯一的其他选项是 OneTime，这意味着仅在建立绑定时才从源属性更新目标。使用 OneTime 时，当源属性稍后更改时不会发生更新。如果源没有通知机制，可以使用 OneTime。

还要注意，显示当前值的 TextBlock 现在有一个指向 RgbViewModel 的绑定。
