

```
<Image
    Height="119" HorizontalAlignment="Left"
    Margin="352,34,0,0" Name="image1" Stretch="Fill"
    VerticalAlignment="Top" Width="120"
    Source="\\WpfApp1;component/Images/hot.gif"
/>
```

下面示例展示了 Image 控件最常用的属性。你也可以使用示例，将图片文件从绝对路径添加到 Image 控件，以便在 WPF 窗口中显示。

| Image 控件 – C# 代码 |
| :--- |
| // Set values to Image properties |
| image1.Stretch = Stretch.Fill; |
| image1.Source = new BitmapImage( |
| new Uri(@"pack://application:,,/" + |
| Assembly.GetExecutingAssembly().GetName().Name |
| + ";component/Images/Microsoft.png", |
| UriKind.Absolute)); |

下面是演示，展示如何使用 C# 代码在 Image 控件上显示图片。

![](img/f685298421d5753c51fd9d68f58028f7_83_0.png)

存储在数据库中的图片以 BLOB 形式存储，或者在关系型数据库中以 BYTEA 形式存储。图片将作为这些二进制数据类型之一存储。

下面是一个示例，展示如何在二进制数据类型下获取图片并在 Image 控件上显示。

### Image 控件 – C# 代码

```
///Initializes the MemoryStream object
MemoryStream ms = new MemoryStream ();
///Initializes the FileStream object
FileStream stream = new FileStream (
    @"Images/surface.jpg", FileMode.Open, FileAccess.Read);
ms.SetLength (stream.Length);
stream.Read (ms.GetBuffer(), 0, (int)stream.Length);
///Initializes the BitmapImage object
BitmapImage src = new BitmapImage ();
src.BeginInit ();
/// Set FileStream object to BitmapImage 's properties
src.StreamSource = stream;
src.EndInit ();
image2.Stretch = Stretch.None;
image2.Source = src;
```

下面是由上述示例中的 C# 生成的演示。

![](img/f685298421d5753c51fd9d68f58028f7_84_0.png)

## 1.4. 日期时间

日期控件用于显示和选择日历信息。根据 UI 上的业务事务场景，你可以使用 DatePicker 或 Calendar 控件来满足你的特定意图。

### 1.4.1. DatePicker 控件

DatePicker 控件表示一个显示日期和时间信息的控件。该示例还创建了一个 DatePicker 控件，用于显示员工的入职日期。

| DatePicker 控件 - XAML 代码 |
| :--- |

```
<DatePicker
    Height="25" HorizontalAlignment="Left"
    Margin="109,322,0,0" Name="datePicker1"
    VerticalAlignment="Top" Width="121" />
```

下面是演示窗口，你可以在其中为特定员工选择入职日期。

![](img/f685298421d5753c51fd9d68f58028f7_86_0.png)

备注，DatePicker 控件允许用户通过在文本字段中输入日期或使用下拉式 Calendar 控件来选择日期。

### 1.4.2. Calendar 控件

Calendar 控件表示一个使用可视化日历显示来使用户能够选择日期的控件。该示例还创建了一个用于选择日期的 Calendar 控件。

### Calendar 控件 - XAML 代码

```
<Calendar
    x:Name="Calendar1"
    HorizontalAlignment="Left" Margin="10,10,0,0"
    VerticalAlignment="Top"
    MouseDoubleClick="Calendar_MouseDoubleClick" />
```

这个 C# 示例程序使用 System.IO 命名空间中的 Directory.GetFiles 方法，并在 ListBox 控件上显示与所选年份相同年份创建的文件名。

### Calendar 控件 – C# 代码

```
private void Calendar_MouseDoubleClick(object sender, MouseButtonEventArgs e)
{
    // Clear the all list box items in ListBox object
    listBox1.Items.Clear();
    label1.Content =
    Calendar1.SelectedDate?.ToString("dd/MMM/yyyy");
    // Go through D: drive and get files by using FileInfo object
    foreach (FileInfo fileInfo in new
    DirectoryInfo("D:\\\\").GetFiles())
    {
        if(fileInfo.CreationTime.Year ==
        Calendar1.SelectedDate?.Year)
        listBox1.Items.Add(fileInfo.Name);
    }
}
```

下面是上述示例的演示。你可以看到 D: 驱动器中与所选年份相同年份创建的文件列表。

![](img/f685298421d5753c51fd9d68f58028f7_87_0.png)

## 1.5. 用户信息

用户信息控件提供上下文反馈或澄清应用程序的用户界面。用户通常无法与这些控件进行交互。

### 1.5.1. Popup 控件

Popup 控件表示一个带有内容的弹出窗口。下面的示例展示了如何通过 XAML 代码创建 Popup 控件。

| Popup 控件 - XAML 代码 |
| :--- |
| <Popup Name="myPopup" |
| PlacementTarget="{Binding ElementName=image1}"> |
| <TextBlock Name="myPopupText" |
| Background="LightBlue" |
| Foreground="Blue"> |
| Popups can be of any shape but are always contained within a rectangular bounding box. |
| </TextBlock> |
| </Popup> |

你可以通过设置 PlacementTarget、PlacementRectangle、Placement、HorizontalOffset 和 VerticalOffset 属性来定位弹出窗口。

下面的插图展示了一个 Popup 控件，它以文本作为父级，并定位于 Image 控件。

![](img/f685298421d5753c51fd9d68f58028f7_89_0.png)

注意：要将文本作为特定控件上的提示文本显示，可以使用其 ToolTip 属性。

### 1.5.2. ProgressBar 控件

ProgressBar 控件指示操作的进度。下面的示例展示了如何通过 XAML 代码创建两个 ProgressBar 控件和两个 TextBlock 控件。

### ProgressBar - XAML 代码

```
<Grid>
<ProgressBar x:Name="progressBarScan1"
    HorizontalAlignment="Left" Height="20"
    Margin="21,35,0,0" VerticalAlignment="Top"
    Width="547" />
<Button x:Name="buttonScan" Content="Scan"
    HorizontalAlignment="Left" Margin="21,74,0,0"
    VerticalAlignment="Top" Width="75" />
<TextBlock x:Name="textBlock1"
    HorizontalAlignment="Left" Margin="21,10,0,0"
    TextWrapping="Wrap" Text="" VerticalAlignment="Top"
    Width="547" />
<ProgressBar x:Name="progressBarScan2"
    HorizontalAlignment="Left" Height="20"
    Margin="21,78,0,0" VerticalAlignment="Top"
    Width="547" />
<TextBlock x:Name="textBlock2"
    HorizontalAlignment="Left" Margin="21,60,0,0"
    TextWrapping="Wrap" Text="" VerticalAlignment="Top"
    Width="547" />
</Grid>
```

要更新 ProgressBar 控件的进度，并使其在窗口或窗体上正确刷新，需要使用 Dispatcher 类的 Invoke 方法来更新 ProgressBar 的进度，并使其正确刷新。

下面是带有指定文件夹名称参数的 ScanFolders 方法示例。

| ScanFolders 方法 – C# 代码 |
| :--- |

```
private void ScanFolders (string path)
{
    UpdateProgressBarDelegate updateProgressBar1 = new
    UpdateProgressBarDelegate (progressBarScan1.SetValue);
    //Get all sub folders by using GetDirectories method
    String [] folders = Directory.GetDirectories (path);
    progressBarScan1.Minimum = 0;
    progressBarScan1.Value = 0;
    //Set Maximum property is number of files in each folder
    progressBarScan1.Maximum = folders.Count ();
    for (double j = 0; j < folders.Count (); j++)
    {
    textBlock1.Text = folders [(int)j];
    Dispatcher.Invoke(updateProgressBar1,
    DispatcherPriority.Background,
    new object[] { ProgressBar.ValueProperty, j});
    // Suspend 1 millisecond before going to the next action
    System.Threading.Thread.Sleep(15);
    ScanFolders (textBlock1.Text);
    }
    progressBarScan1.Value = progressBarScan1.Maximum;
}
```

然后，上面的 ScanFolders 可以如下在 buttonScan_Click 处理程序中调用。

### buttonScan_Click 方法 – C# 代码

```
private delegate void UpdateTextBlockDelegate (
    DependencyProperty dp, Object title);
private delegate void UpdateProgressBarDelegate (
    DependencyProperty dp, Object value);
```

```
private void buttonScan_Click (object sender, RoutedEventArgs e)
{
    string path = @"D:\NewBookProject\ITBOOKS\WPF\";
    // Call ScanFolders method with specific path
    ScanFolders (path);
}
```

程序启动后，你可以单击 ProgressBar 按钮，下面是一个演示，展示如何更新 ProgressBar 控件的值以及 TextBlock 控件上的文件夹名称。

