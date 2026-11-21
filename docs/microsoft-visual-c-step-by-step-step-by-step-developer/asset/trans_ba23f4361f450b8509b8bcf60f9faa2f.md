

- 7. 将 customersTabularView Grid 控件中 id、title、firstName 和 lastName TextBox 及 ComboBox 控件的 XAML 标记复制到新的 Grid 控件中，紧跟在 TextBox 控件之后。将 id 控件放在第 0 行，title 控件放在第 1 行，firstName 控件放在第 2 行，lastName 控件放在第 3 行。将所有四个控件放在第 1 列。另外，通过在控件名称前加上字母 c（表示 column）来更改控件名称。此最终更改是必要的，以避免与 customersTabularView Grid 控件中现有控件的名称冲突。

```
<TextBlock Grid.Row="3" Grid.Column="0" HorizontalAlignment="Center"
    TextWrapping="Wrap" Text="Last Name" .../>
<TextBox Grid.Row="0" Grid.Column="..." x:Name="cId" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20" IsReadOnly="True"/>
<TextBox Grid.Row="2" Grid.Column="1" x:Name="cFirstName" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
<TextBox Grid.Row="3" Grid.Column="1" x:Name="cLastName" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
<ComboBox Grid.Row="1" Grid.Column="1" x:Name="cTitle" HorizontalAlignment="Stretch"
    VerticalAlignment="Center" FontSize="20">
    <ComboBoxItem Content="Mrs"/>
    <ComboBoxItem Content="Ms"/>
    <ComboBoxItem Content="Miss"/>
    <ComboBoxItem Content="Mrs"/>
</ComboBox>
```

- 8. 将 customersTabularView Grid 控件中电子邮件地址和电话号码的 TextBlock 和 TextBox 控件复制到新的 Grid 控件中，将它们放在 cTitle ComboBox 控件之后。将 TextBlock 控件放在第 0 列、第 4 行和第 5 行，将 TextBox 控件放在第 1 列、第 4 行和第 5 行。将电子邮件 TextBox 控件的名称更改为 cEmail，将电话 TextBox 控件的名称更改为 cPhone。删除 cEmail 和 cPhone 控件的 Width 属性，并将其 HorizontalAlignment 属性设置为 Stretch。

```
<ComboBox ...>
...
</ComboBox>
<TextBlock Grid.Row="4" Grid.Column="0" HorizontalAlignment="Center" TextWrapping="Wrap"
    Text="Email" VerticalAlignment="Center" FontSize="20"/>
<TextBox Grid.Row="4" Grid.Column="1" x:Name="cEmail" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="5" Grid.Column="0" HorizontalAlignment="Center"
    TextWrapping="Wrap" Text="Phone" VerticalAlignment="Center" FontSize="20"/>
<TextBox Grid.Row="5" Grid.Column="1" x:Name="cPhone" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
```

设计视图窗口应显示如下的列式布局：

![](img/9e8943a8ec32fe260d556824a524bdf0_697_0.png)

- 9. 返回 customersTabularView Grid 控件的 XAML 标记，并按如下方式将 Visibility 属性设置为 Visible：

```
<Grid x:Name="customersTabularView" Margin="10,20,10,20" Visibility="Visible">
```

- 10. 在 customersColumnarView Grid 控件的 XAML 标记中，按如下方式将 Visibility 属性设置为 Collapsed：

```
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Collapsed">
```

设计视图窗口应显示 Customers 窗体的原始表格布局。这是应用将使用的默认视图。

您现在已定义将在窄视图中出现的布局。您可能会担心，本质上您所做的只是复制了许多控件并以不同的方式对其进行布局。如果运行窗体并在视图之间切换，一个视图中的数据将如何传输到另一个视图？例如，如果在应用全屏运行时输入客户详细信息，然后切换到窄视图，新显示的控件将不会包含您刚刚输入的相同数据。UWP 应用通过使用数据绑定来解决此问题。这是一种可将同一数据片段关联到多个控件的技术。随着数据的变化，所有控件都会显示更新后的信息。您将在第 26 章“在通用 Windows 平台应用中显示和搜索数据”中了解此工作原理。目前，您只需考虑如何在视图更改时使用可视状态管理器在布局之间切换。您可以使用触发器，当显示的某个方面（例如高度或宽度）发生变化时，这些触发器会提醒可视状态管理器。您可以在应用的 XAML 标记中定义这些触发器执行的可视状态转换。您将在下一个练习中执行此操作。

## 使用可视状态管理器修改布局

- 1. 在 Customers 页面的 XAML 窗格中，在 customersColumnarView Grid 控件的结束 </Grid> 标记之后，添加以下以粗体显示的标记：

```
<Grid x:Name="CustomersColumnView" Margin="10,20,10,20" Visibility="Visible">
...
</Grid>
<VisualStateManager.VisualStateGroups>
<VisualStateGroup>
<VisualState x:Name="TabularLayout">
<VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

通过实现一个或多个可视状态组来定义可视状态转换。每个可视状态组指定当可视状态管理器切换到此状态时应发生的转换。每个状态都应赋予有意义的名称，以帮助您识别其目的。

- 2. 将以下以粗体显示的可视状态触发器添加到可视状态组中：

```
<VisualStateManager.VisualStateGroups>
<VisualStateGroup>
<VisualState x:Name="TabularLayout">
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="660"/>
</VisualState.StateTriggers>
</VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

当窗口宽度低于 660 像素时，此触发器将触发。这是 Customers 页面上的控件和标签开始换行且难以使用的宽度。

- 3. 在触发器定义之后，将以下以粗体显示的代码添加到 XAML 标记中：

```
<VisualStateManager.VisualStateGroups>
<VisualStateGroup>
<VisualState x:Name="TabularLayout">
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="660"/>
</VisualState.StateTriggers>
<VisualState.Setters>
<Setter Target="CustomersTabularView.Visibility" Value="Visible"/>
<Setter Target="CustomersColumnView.Visibility" Value="Collapsed"/>
</VisualState.Setters>
</VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

此代码指定触发器触发时发生的操作。在此示例中，操作是通过使用 Setter 元素定义的。Setter 元素指定要设置的属性以及属性应设置的值。对于此视图，Setter 命令会更改指定属性的值。customersTabularView Grid 控件将变为可见，而 customersColumnarView Grid 控件将折叠（变为不可见）。

- 4. 在 TabularLayout 可视状态定义之后，添加以下标记，该标记定义切换到列式视图的等效功能：

```
<VisualStateManager.VisualStateGroups>
    <VisualStateGroup>
        <VisualState x:Name="TabularLayout">
            ...
        </VisualState>
        <VisualState x:Name="ColumnarLayout">
            <VisualState.StateTriggers>
                <AdaptiveTrigger MinWindowWidth="0"/>
            </VisualState.StateTriggers>
            <VisualState.Setters>
                <Setter Target="customersTabularView.Visibility" Value="Collapsed"/>
                <Setter Target="customersColumnarView.Visibility" Value="Visible"/>
            </VisualState.Setters>
        </VisualState>
    </VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

当窗口宽度低于 660 像素时，应用将切换到 ColumnarLayout 状态；customersTabularView Grid 控件将折叠，而 customersColumnarView Grid 控件将变为可见。

- 5. 在“调试”菜单上，选择“开始调试”。应用将启动并全屏显示 Customers 窗体。数据将使用表格布局显示。

- 6. 调整 Customers 应用窗口的大小以窄视图显示窗体。当窗口宽度低于 660 像素时，显示将切换到列式布局。

- 7. 调整 Customers 应用窗口的大小使其宽于 660 像素（或将其最大化为全屏）。Customers 窗体将恢复为表格布局。

- 8. 返回 Visual Studio 并停止调试。

## 将样式应用于 UI

既然您已解决应用基本布局的机制，下一步是应用一些样式，使 UI 看起来更具吸引力。

UWP 应用中的控件具有多种属性，可用于更改元素的字体、颜色、大小和其他属性等功能。您可以设置这些属性

