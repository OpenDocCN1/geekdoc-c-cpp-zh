

```
CurrentImage.Source = updatedImage;
)
else
    CurrentImage.Source = new BitmapImage(new
    Uri("/Images/image_unavailable.png", UriKind.Relative));
}
else
    CurrentImage.Source = new BitmapImage(new Uri("/Images/
    image_unavailable.png", UriKind.Relative));
}, null);
)
```

代码片段 MeasurementLog.xaml.cs

在完成图像处理代码后，您现在只需添加负责在更新需要计算器的度量时显示计算器插件的代码即可。为此，您需要找到一种方法，将度量名称列中使用的 TextBlock 控件更改为 HyperlinkButton 控件，以便用户有可点击的内容来触发计算器的显示。要进行此切换，唯一的方法是为 DataGrid 控件的 LoadingRow 事件创建一个新的事件处理程序。在以下代码中，会检查当前度量日志条目，看是否有关联的计算器控件。如果有，则会创建一个带有单击事件处理程序的新 HyperlinkButton 控件，该处理程序将显示一个包含相应计算器控件的新模态 ChildWindow。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_327_0.png)

```
private void MeasurementLogGrid_LoadingRow(object sender, DataGridRowEventArgs e)
{
    MeasurementLogEntry entry = e.Row.DataContext as MeasurementLogEntry;

    // if this entry has a valid calculator associated then change the TextBlock
    // to a HyperlinkButton that when clicked will use the Activator object to
    // dynamically create the appropriate calculator plug-in

    if (entry.Measurement.MeasurementCalculators.Count > 0)
    {
        TextBlock measurementName = MeasurementLogGrid.Columns[0].
        GetCellContent(e.Row) as TextBlock;

        if (measurementName != null)
        {
            DataGridCell cell = measurementName.Parent as DataGridCell;
            HyperlinkButton calculatorLink = new HyperlinkButton();
            calculatorLink.Content = entry.Measurement.measurement_name;

            // Replace the TextBlock with the HyperlinkButton control
            cell.Content = calculatorLink;
        }
    }
}
```

要动态创建计算器插件的实例，您需要使用静态 Activator 类及其 CreateInstance 方法。CreateInstance 将 Type 对象作为其参数，而目前您只有类型字符串。别担心——静态 Type 类有一个 GetType 方法，它（出乎意料地）接受字符串。但是请记住，您需要创建 IMeasurementCalculator 接口的实例，以便挂钩控件的 CalculationComplete 事件并更新所选度量日志条目的值。所有这些都应在新创建的 HyperlinkButton 控件的单击事件处理程序中进行。以下代码显示了此事件处理程序的实现。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_328_0.png)

```
calculatorLink.Click += (s, ev) =>
{
    ChildWindow modalWindow = new ChildWindow();
    IMeasurementCalculator calc =
    Activator.CreateInstance(Type.GetType(String.Format("FitnessTrackerPlus.Views.MeasurementCalculators.{0}", entry.MeasurementCalculator.type_name)))
    as IMeasurementCalculator;

    calc.CalculationCancelled += (se, eve) => { modalWindow.Close(); };
    calc.CalculationComplete += (se, eve) =>
    {
        modalWindow.Close();

        entry.value = calc.CalculatedValue;
        context.SubmitChanges();
    };

    modalWindow.Title = String.Format("{0} Calculator",
    entry.Measurement.measurement_name);
    modalWindow.Content = calc;
    modalWindow.Show();
};
```

代码片段 MeasurementLog.xaml.cs

## 计算器控件

FitnessTrackerPlus 的此版本提供了一个计算器插件控件，以帮助用户计算 BMI。该计算方法非常普遍，可以在大多数健身书籍中找到，也可以在 Wikipedia 或许多其他健身网站上在线查找。当然，实际的计算方程式虽然有趣，但并非本主题的主要焦点。相反，本节将重点介绍用户界面，以及 IMeasurementCalculator 实现，这些是代码后台正确创建和使用插件控件及其计算值所必需的。

## 计算身体质量指数

在代码后台逻辑中，您使用了 Activator 类来创建相应计算器控件的实例，且所有计算器类型字符串均以 FitnessTrackerPlus.Views.Measurement.Calculators 开头。因此，您应计划将新计算器控件添加到 Views.Measurement.Calculators 文件夹，IMeasurementCalculator 接口类目前当然就位于该文件夹中。对于此控件，您应向该文件夹添加一个名为 BodyMassIndexCalculator 的新 UserControl。此计算器要求用户以标准单位或公制单位输入身高和体重。在以下 XAML 代码中，使用 DataForm 控件生成实际用户界面。虽然您不是使用 WCF RIA Services 返回的实体，但请注意，您仍然可以使用 DataForm 并手动添加适当的表单标签，以帮助引导用户完成数据输入过程。清单 7-1 显示了 BodyMassIndexCalculator 控件所需的 XAML 代码。

```
LISTING 7-1: BodyMassIndexCalculator.xaml

<UserControl x:Class="FitnessTrackerPlus.Views.Measurement.Calculators.BodyMassIndexCalculator"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:data_form_clr="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Data.DataForm.Toolkit">
    <UserControl.Resources>
        <Style x:Key="BodyMassIndexFormStyle"
            TargetType="data_form:DataForm">
            <Setter Property="AutoEdit" Value="True" />
            <Setter Property="AutoGenerateFields" Value="False" />
            <Setter Property="Foreground" Value="#FF000000" />
        </Style>
        <Style x:Key="SmallTextBoxStyle" TargetType="TextBox">
            <Setter Property="FontSize" Value="10" />
            <Setter Property="TextAlignment" Value="Center" />
            <Setter Property="Width" Value="60" />
        </Style>
    </UserControl.Resources>
    <data_form:DataForm x:Name="BodyMassIndex" Style="{StaticResource BodyMassIndexFormStyle}"
        <data_form:DataForm.EditTemplate>
        <DataTemplate>
        <StackPanel>
        <data_form:DataField Label="Unit of Measure">
            <ComboBox x:Name="Units">
                <ComboBoxItem Content="Standard (lbs, in)" />
                <ComboBoxItem Content="Metric (kg, cm)" />
            </ComboBox>
        </data_form:DataField>
        <data_form:DataField>
            <data_form:DataField Label="Height">
                <TextBox x:Name="HeightText"
                    Text="{Binding Path=Height, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
            </data_form:DataField>
        </data_form:DataField>
        <data_form:DataField>
            <data_form:DataField Label="Weight">
                <TextBox x:Name="WeightText"
                    Text="{Binding Path=Weight, Mode=TwoWay}" Style="{StaticResource SmallTextBoxStyle}" />
            </data_form:DataField>
        </data_form:DataField>
</StackPanel>
</DataTemplate>
</data_form:DataForm.EditTemplate>
</data_form:DataForm>
</UserControl>
```

如果您在想是否可以在不使用 WCF RIA Services 实体的情况下仍然获得 DataForm 验证的好处，那么请放心。正如您很快将看到的，您可以轻松地将 DataForm 的 CurrentItem 属性设置为任何自定义类，并仍然使用通常在 WCF RIA Services 元数据文件中提供的验证规则和数据注释。因为您不是使用从 WCF RIA Services 公开的任何现有实体，所以您需要先在代码后台文件中创建一个名为 BodyMassIndexParams 的新类。此类将保存 DataForm 中的控件将绑定到的 Height 和 Weight 属性。通过为 System.ComponentModel.DataAnnotations 命名空间添加语句，您可以轻松地向这两个属性添加验证特性。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_330_0.png)

```
public class BodyMassIndexParams
{
    [Required]
    [Display(Name="Height")]
    public double? Height { get; set; }

    [Required]
    [Display(Name = "Weight")]
    public double? Weight { get; set; }
}
```

代码片段 BodyMassIndexCalculator.xaml.cs

现在您有了一个用于保存绑定值的类，可以在 Loaded 事件处理程序中将 DataForm 的 CurrentItem 属性设置为 BodyMassIndexParams 的新空实例。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_330_1.png)

```
Loaded += (s, e) =>
{
    BodyMassIndexEditor.CommandButtonsVisibility =
    DataFormCommandButtonsVisibility.Commit |
    DataFormCommandButtonsVisibility.Cancel;
    BodyMassIndexEditor.EditEnd += new
    EventHandler<BodyMassIndexEditor.EndEditEventArgs>(BodyMassIndexForm_EditEnded);
    BodyMassIndexEditor.CurrentItem = new BodyMassIndexParams
    {
        Height = null,
        Weight = null
    };
};
```

代码片段 BodyMassIndexCalculator.xaml.cs

如前所述，度量日志页面的代码后台依赖于仅使用 IMeasurementCalculator 对象来实际更新数据库中的值。BodyMassIndexCalculator 类需要实现所需的属性和事件，以便插件能够正常工作。

