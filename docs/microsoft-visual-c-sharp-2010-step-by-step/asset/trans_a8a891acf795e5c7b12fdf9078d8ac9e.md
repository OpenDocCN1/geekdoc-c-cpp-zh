
正在转换回适合该类的适当类型的值。在此示例中，ConvertBack 方法将数据从字符串（在组合框的 Text 属性中显示）转换为相应的 Title 值。

- 5. 在“生成”菜单上，单击“生成解决方案”。验证解决方案是否正确编译，如有必要，更正任何错误并重新生成解决方案。

将窗体上的组合框和滑块控件绑定到 TicketOrder 类中的属性。

- 1. 返回显示 TicketForm.xaml 文件的设计视图窗口。

- 2. 在 XAML 窗格中，将 PrivilegeLevelConverter 对象作为资源添加到窗口，并指定键值为 privilegeLevelConverter，如下面的粗体所示：

```
<Window.Resources>
    <ticketOrder:TicketOrder x:Key="orderData" />
    <ticketOrder:PrivilegeLevelConverter x:Key="privilegeLevelConverter" />
</Window.Resources>
```

- 3. 找到 privilegeLevel 组合框控件的定义，并使用 errorStyle 样式对控件进行样式设置。在组合框项列表之后，添加下面所示的粗体 XAML 代码，以将组合框的 Text 属性绑定到 orderData 对象中的 Title 属性，并将 titleConverter 资源指定为提供转换器方法的对象：

```
<ComboBox Style="{StaticResource errorStyle}" ... Name="privilegeLevel" ...>
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="PrivilegeLevel"
            Converter="{StaticResource privilegeLevelConverter}" >
            <Binding.ValidationRules>
                <ExceptionValidationRule />
            </Binding.ValidationRules>
        </Binding>
    </ComboBox.Text>
    ...
</ComboBox>
```

- 4. 修改 numberOfTickets 滑块控件的定义。应用 errorStyle 样式，并将 Value 属性绑定到 orderData 对象的 NumberOfTickets 属性，如下面的粗体所示：

```
<Slider Style="{StaticResource errorStyle}" Height="22"
HorizontalAlignment="Left" Margin="156,171,0,0", Name="numberOfTickets"
VerticalAlignment="Top" Width="205" SmallChange="1"
TickPlacement="BottomRight" Maximum="10" IsSnapToTickEnabled="True" >
    <Slider.Value>
        <Binding Source="{StaticResource orderData}" Path="NumberOfTickets">
            <Binding.ValidationRules>
                <ExceptionValidationRule />
            </Binding.ValidationRules>
        </Binding>
    </Slider.Value>
</Slider>
```

- 5. 在“视图”菜单上，单击 **代码** 以切换到显示 TicketForm.xaml.cs 文件的 **代码和文本编辑器** 窗口。

- 6. 更改 `purchaseTickets_Click` 方法中的代码，如下面的粗体所示：

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    Binding ticketOrderBinding =
        BindingOperations.GetBinding(PrivilegeLevel, ComboBox.TextProperty);
    TicketOrder ticketOrder = ticketOrderBinding.Source as TicketOrder;
    MessageBox.Show(ticketOrder.ToString(), "Purchased");
}
```

此代码在消息框中显示订单的详细信息。（它仍然不会实际将票据订单保存到任何位置。）`BindingOperations` 类的静态 `GetBinding` 方法返回对指定属性绑定的对象的引用。在此示例中，`GetBinding` 方法检索绑定到标题组合框 `Text` 属性的对象。这应该是 `orderData` 资源所引用的同一对象。事实上，代码可以查询 `eventList`、`customerReference`、`privilegeLevel` 或 `numberOfTickets` 控件的任何绑定属性来检索相同的引用。该引用作为 `Binding` 对象返回。然后，代码在显示其详细信息之前将此 `Binding` 对象强制转换为 `TicketOrder` 对象。

现在可以再次运行应用程序，查看验证的执行情况。

## 运行应用程序并测试验证

- 1. 在 **调试** 菜单上，单击 **启动但不调试** 以生成并运行应用程序。

- 2. 在 **特权级别** 组合框中，单击 **高级**。

- 3. 将 **票数** 滑块设置为 5。

`TicketOrder` 类中的 `CheckPrivilegeAndNumberOfTickets` 方法生成一个异常，因为特权级别和票数不匹配。**票数** 滑块带有红色边框突出显示。将鼠标指针放在 **票数** 滑块上，并验证屏幕提示文本“此特权级别的票数过多”是否出现。

- 4. 在 **特权级别** 组合框中，单击 **执行级**。

尽管特权级别现在足以让客户订购 5 张票，但滑块仍然保持突出显示。

- 5. 将 **票数** 滑块设置为 6。

验证红色突出显示是否消失。验证仅在更改控件中的值时发生，而不是在更改其他控件的值时发生。

- 6. 在特权级别组合框中，单击 **标准**。

组合框被突出显示。如果将鼠标光标悬停在组合框上，它应显示消息“票数的特权级别过低”。

- 7. 将票数滑块设置为 5。

滑块控件现在也被突出显示。

- 8. 在“文件”菜单上，单击“购买”。

将出现一个消息框，显示订单的特权级别（标准）和票数（5）：此外，事件和客户参考均为空白。尽管窗体包含错误和缺失的数据，您仍然可以进行购买！

- 9. 单击“确定”，然后在 customerReference 文本框中键入 C1234，但不要单击此文本框以外的位置。

- 10. 在“文件”菜单上，再次单击“购买”。

消息框不包含客户参考。这是因为窗体上的 customerReference 文本框未失去焦点。请记住，如前所述，文本框的数据绑定验证仅在用户单击窗体上的另一个控件时才发生。数据本身也是如此：默认情况下，仅当文本框失去焦点时，数据才会复制到 orderData 对象。事实上，正是将数据从窗体复制到 orderData 对象的操作触发了验证。

- 11. 单击“确定”，然后单击事件组合框并选择 Little Mudford Festival。

- 12. 在“文件”菜单上，单击“购买”。

这次，消息框显示窗体中的所有详细信息。

- 13. 单击“确定”，关闭应用程序，然后返回到 Visual Studio 2010。

从本练习可以看出，尽管验证成功交叉检查了特权级别和票数控件，但在应用程序可用之前，仍有更多工作要做。

## 更改验证发生的时间点

该应用程序的问题是验证发生的时间不正确、应用不一致，并且实际上无法防止用户提供不一致的数据。您只需要一种处理验证的替代方法。解决方案是仅在用户尝试购买时检查用户的输入。这样，您可以确保用户已完成所有数据的输入并且数据是一致的。如果有任何问题，您可以显示错误消息，并在问题更正之前防止使用数据。在以下练习中，您将修改应用程序，将验证推迟到用户尝试购买票据时。

## 显式验证数据

- 1. 返回显示 TicketForm.xaml 的设计视图窗口。在 XAML 窗格中，修改 privilegeLevel 组合框的绑定，并将 UpdateSourceTrigger 属性设置为“Explicit”，如下面的粗体所示：

```
<ComboBox ... Name="privilegeLevel" ... >
    ...
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="PrivilegeLevel"
            Converter="{StaticResource privilegeLevelConverter}">
        UpdateSourceTrigger="Explicit" >
        </Binding>
    </ComboBox.Text>
</ComboBox>
```

UpdateSourceTrigger 属性控制用户输入的信息何时发送回底层 TicketOrder 对象并进行验证。将此属性设置为“Explicit”会推迟此同步，直到应用程序使用代码显式执行它为止。

- 2. 修改 eventList、customerReference 和 numberOfTickets 控件的绑定，以将 UpdateSourceTrigger 属性设置为“Explicit”：

```
<ComboBox ... Name="eventList" ... >
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="EventName"
            UpdateSourceTrigger="Explicit" >
        </Binding>
    </ComboBox.Text>
</ComboBox>
...
```

```
<TextBox ... Name="customerReference" ... >
    <TextBox.Text>
        <Binding Source="{StaticResource orderData}" Path="CustomerReference"
            UpdateSourceTrigger="Explicit" >
        </Binding>
    </TextBox.Text>
</TextBox>
...
```

```
<Slider ... Name="numberOfTickets" ... >
    <Slider.Value>
        <Binding Source="{StaticResource orderData}" Path="NumberOfTickets"
            UpdateSourceTrigger="Explicit" >
```
