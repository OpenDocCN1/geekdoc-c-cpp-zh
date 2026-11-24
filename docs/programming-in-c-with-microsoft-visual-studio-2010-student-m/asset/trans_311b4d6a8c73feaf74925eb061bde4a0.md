

## 任务 2：创建用户界面

- 1. 将 TextBox、Button 和 Label 控件添加到 MainWindow 窗口中。将它们放置在窗口中的任何位置。
  - a. 在“解决方案资源管理器”中，双击 MainWindow.xaml。
  - b. 单击“工具箱”选项卡。
  - c. 如果“工具箱”的“常见 WPF 控件”部分尚未打开，请将其展开。
  - d. 将 TextBox 控件拖动到 MainWindow 窗口中的任何位置。
  - e. 单击“工具箱”选项卡。
  - f. 将 Button 控件拖动到 MainWindow 窗口中的任何位置。
  - g. 单击“工具箱”选项卡。
  - h. 将 Label 控件拖动到 MainWindow 窗口中的任何位置。

- 2. 使用“属性”窗口，根据以下表格中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | Name | inputTextBox |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,12,0,0 |
| | Text | 0 |
| | VerticalAlignment | Top |
| | Width | 120 |
| Button | Name | convertButton |
| | Content | Convert |
| | Height | 23 |
| | HorizontalAlignment | Left |
| | Margin | 138,12,0,0 |
| | VerticalAlignment | Top |
| | Width | 75 |
| Label | Name | binaryLabel |
| | Content | 0 |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,41,0,0 |
| | VerticalAlignment | Top |
| | Width | 120 |

- a. 在 MainWindow 窗口中，单击 TextBox 控件。
- b. 在“属性”窗口中，单击 TextBox 提示旁边的文本 textBox1，然后将名称更改为 inputTextBox。
- c. 在“属性”窗口的属性列表中，找到 Height 属性，然后将其更改为 28。
- d. 对 TextBox 控件的其余属性重复此过程。
- e. 在 MainWindow 窗口中，单击 Button 控件。
- f. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。
- g. 在 MainWindow 窗口中，单击其中一个 Label 控件。
- h. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。
- i. 在 MainWindow 窗口中，单击另一个 Label 控件。
- j. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。

MainWindow 窗口应如以下屏幕截图所示。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_495_0.png)

## 任务 3：添加代码以生成整数值的二进制表示

- 1. 为按钮的 Click 事件创建事件处理程序：
  - a. 在 MainWindow 窗口中，单击 Button 控件。
  - b. 在“属性”窗口中，单击“事件”选项卡。
  - c. 在事件列表中，双击 Click 事件。

- 2. 在 convertButton_Click 方法中，添加代码以读取用户在 inputTextBox TextBox 控件中输入的数据，然后将其转换为 int 类型。将整数值存储在名为 i 的变量中。使用 int 类型的 TryParse 方法执行转换。如果用户输入的文本无效，则显示包含文本“TextBox does not contain an integer”的消息框，然后执行 return 语句以退出方法：

  - 将以下代码示例中的代码添加到 convertButton_Click 方法。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Got the integer entered by the user
    int i;
    if (!int.TryParse(inputTextBox.Text, out i))
    {
        MessageBox.Show("TextBox does not contain an integer");
        return;
    }
}
```

- 3. 检查用户输入的值不是负数（整数到二进制的转换算法不适用于负数）。如果是负数，则显示包含文本“Please enter a positive number or zero”的消息框，然后从方法中返回：

  - 将以下代码示例中的语句添加到 convertButton_Click 方法中，位于上一步添加的代码之后。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Check that the user has not entered a negative number
    if (i < 0)
    {
        MessageBox.Show("Please enter a positive number or zero");
        return;
    }
}
```

- 4. 声明一个名为 remainder 的整数变量，并将其初始化为零。在算法的每次迭代中，您将使用此变量来保存将 i 除以 2 后的余数。

  您的代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Remainder will hold the remainder after dividing i by 2
    // after each iteration of the algorithm
    int remainder = 0;
}
```

- 5. 声明一个名为 binary 的 StringBuilder 变量并实例化它。您将使用此变量来构造表示 i 的二进制值的位字符串。

  您的代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Binary will be used to construct the string of bits
    // that represent i as a binary value
    StringBuilder binary = new StringBuilder();
}
```

- 6. 添加一个 do 循环，执行以下任务：
  - a. 计算将 i 除以 2 后的余数，然后将此值存储在 remainder 变量中。
  - b. 将 i 除以 2。
  - c. 将 remainder 的值作为前缀添加到 binary 变量正在构造的字符串的开头。
  当 i 小于或等于零时，终止 do 循环。

  注：要将数据作为前缀插入 StringBuilder 对象，请使用 StringBuilder 类的 Insert 方法，然后在位置 0 插入数据的值。

  您的代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Generate the binary representation of i
    do
    {
        remainder = i % 2;
        i = i / 2;
        binary.Insert(0, remainder);
    }
    while (i > 0);
}
```

- 7. 在 binaryLabel Label 控件中显示 binary 变量的值。

  注：使用 ToString 方法检索 StringBuilder 对象构造的字符串。将 Label 控件的 Content 属性设置为显示此字符串。

  您的代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the result
    binaryLabel.Content = binary.ToString();
}
```

您的完成代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Get the integer entered by the user
    int i;
    if (!int.TryParse(inputTextBox.Text, out i))
    {
        MessageBox.Show("TextBox does not contain an integer");
        return;
    }

    // Check that the user has not entered a negative number
    if (i < 0)
    {
        MessageBox.Show("Please enter a positive number or zero");
        return;
    }

    // Remainder will hold the remainder after dividing i by 2
    // after each iteration of the algorithm
    int remainder = 0;

    // Binary will be used to construct the string of bits
    // that represent i as a binary value
    StringBuilder binary = new StringBuilder();

    // Generate the binary representation of i
    do
    {
        remainder = i % 2;
        i = i / 2;
        binary.Insert(0, remainder);
    }
    while (i > 0);

    // Display the result
    binaryLabel.Content = binary.ToString();
}
```

## 任务 4：测试应用程序

1. 在调试模式下生成并运行应用程序以测试您的代码。使用以下表格中显示的测试值，并验证二进制表示是否已生成并显示。

| 测试值 | 预期结果 |
|---|---|
| 0 | 0 |
| 1 | 1 |
| -1 | 消息框显示消息 "Please enter a positive number or zero" |
| 10.5 | 消息框显示消息 "TextBox does not contain an integer" |
| Fred | 消息框显示消息 "TextBox does not contain an integer" |
| 4 | 100 |
| 999 | 1111100111 |
| 65535 | 1111111111111111 |
| 65536 | 10000000000000000 |

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 TextBox 控件中输入表格中“测试值”列的第一个值，然后单击 Calculate。
- c. 验证结果是否与“预期结果”列中的文本匹配。
- d. 对表格中的每一行重复步骤 b 和 c。

2. 关闭应用程序并返回到 Visual Studio：

- • 在“调试”菜单上，单击“停止调试”。

