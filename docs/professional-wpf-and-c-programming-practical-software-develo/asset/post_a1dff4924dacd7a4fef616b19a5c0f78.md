
```xml
<Grid>
    <Label x:Name="label" Content="Hello WPF World"
        HorizontalAlignment="Left" Margin="202,93,0,0"
        VerticalAlignment="Top" />
    <Button x:Name="button" Content="Button"
        HorizontalAlignment="Left" Margin="215,267,0,0"
        VerticalAlignment="Top" Width="75"
        Click="button_Click" />
</Grid>
```

Finally, press F5 or click on ▶ Start icon, it will run the WPF App and MainWindow layout looks like.

![](img/f685298421d5753c51fd9d68f58028f7_53_0.png)

Click on Button, you would get AboutUs window that looks like the picture below.

![](img/f685298421d5753c51fd9d68f58028f7_54_0.png)

## 8.2. CenterScreen Property

To open AboutUs window on the center of screen, you can set CenterScreen for WindowStartupLocation property

![](img/f685298421d5753c51fd9d68f58028f7_54_1.png)

Here is XAML code for selecting CenterScreen for WindowStartupLocation property.

### AboutUs window - XAML Code

```
<Window
x:Class="MultiWindows.AboutUs"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:local="clr-namespace:MultiWindows"
mc:Ignorable="d"
Title="AboutUs" Height="300" Width="300"
WindowStartupLocation="CenterScreen">
```

Now, press F5 or click on ▶ Start icon, it will run the WPF App and MainWindow and AboutUs layout looks like.

![](img/f685298421d5753c51fd9d68f58028f7_55_0.png)

Generally, for AboutUs window using Show method is useful when you want to focus both on a child as well as a parent window where you can perform any action on parent window.

> Note: You need to set CenterScreen for WindowStartupLocation property for MainWindow window.

## 8.3. Open Dialog Window

Show dialog is useful when you don't want to focus on parent window after child window is opened and you can't perform any action on parent window, like disable the parent window.

Firstly, you need to add new window and name is SignIn and set CenterOwner for WindowStartupLocation.

![](img/f685298421d5753c51fd9d68f58028f7_56_0.png)

Note: Add two label controls on the SignIn window and enter content User name and Password as above picture.

By using the ShowDialog method, I will show you a demo on how the show dialogue differs from show to open a popup window via the load event of the parent window.

### SignIn window - XAML Code

```
<Window
x:Class="MultiWindows.SignIn"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:local="clr-namespace:MultiWindows"
mc:Ignorable="d"
Title="SignIn" Height="133.663" Width="300"
WindowStartupLocation="CenterOwner"
WindowStyle="None">
<Grid>
    <Label
    x:Name="label" Content="User name" HorizontalAlignment="Left"
    Margin="34,30,0,0" VerticalAlignment="Top"
    RenderTransformOrigin="0.447,0.115"/>
    <Label
    x:Name="label1" Content="Password" HorizontalAlignment="Left"
    Margin="34,61,0,0" VerticalAlignment="Top"
    RenderTransformOrigin="0.5,1.231"/>
    <Label
    x:Name="label2" Content="Please enter your user name and
    password." HorizontalAlignment="Left" Margin="34,4,0"
    VerticalAlignment="Top" RenderTransformOrigin="0.342,0.462"/>
    <TextBox
    x:Name="textBox" HorizontalAlignment="Left" Height="23"
    Margin="116,35,0,0" TextWrapping="Wrap" Text=""
    VerticalAlignment="Top" Width="212"/>
    <PasswordBox
    x:Name="passwordBox" HorizontalAlignment="Left" Height="23"
    Margin="116,64,0,0" VerticalAlignment="Top" Width="212"/>
</Grid>
</Window>
```

Edit MainWindow under design view, select ✖ icon on Properties window and double-clicking Loaded event.

![](img/f685298421d5753c51fd9d68f58028f7_58_0.png)

It will create an event handler for the Loaded and then you can use ShowDialog method to open SignIn window in Window_Loaded() method, and here is example of using ShowDialog method.

### ShowDialog method – C# Code

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    SignIn window = new SignIn();
    window.ShowDialog();
}
```

Again, press F5 or click on ▶ Start icon, it will run the WPF App and MainWindow and SignIn layout looks like

![](img/f685298421d5753c51fd9d68f58028f7_59_0.png)

Now you can't perform action on parent window until closing dialog window or you cannot switch to other windows unless the current window is closed, this type of window is also known as a modal window, and restricts user input.

> Note: A dialog box is a window that is opened by instantiating Window and calling the ShowDialog method. ShowDialog opens a window and doesn't return until the new dialog box has been closed.

## 8.4. Close Dialog Window

If you click the icon on the right top window, it close automatically. But you can close open window by using Close() method as example.

### Close method – C# Code

```
private void buttonCancel_Click(
    object sender, RoutedEventArgs e)
{
    // do something before close
    this.Close();
}
```

Under XAML design view, Add Button control to SignIn window and name is buttonClose. Here is XAML code of buttonClose button.

### buttonClose control - XAML Code

```
<Button
 x:Name="buttonCancel" Content="Cancel"
 HorizontalAlignment="Left" Margin="256,121,0,0"
 VerticalAlignment="Top" Width="75"
 Click="buttonCancel_Click"/>
```

## 8.5. Exit WPF App

By default, a WPF application exits completely when all of its windows are closed. This is not suitable for a background application that minimizes to the system tray, or for programs that cannot operate when their main window is closed.

Always send the confirmation box with Yes/No or OK/Cancel to the user and exit the application if accepted.

![](img/f685298421d5753c51fd9d68f58028f7_60_0.png)

In main window, if you click the top right [box] button or any of the methods call for main application window closer, Window_Closing() grabs the event for shut down if user confirms.

![](img/f685298421d5753c51fd9d68f58028f7_61_0.png)

Here is implementation of Cancel property to cancel closing the WPF window by handling the Closing handler with Show method of MessageBox object.

### Closing event – C# Code

```
```csharp
private void Window_Closing(object sender,
    System.ComponentModel.CancelEventArgs e)
{
    if (MessageBox.Show("Are you sure to exit?", "XOKR",
        MessageBoxButton.OKCancel, MessageBoxImage.Question,
        MessageBoxResult.Cancel) == MessageBoxResult.Cancel)
    {
        e.Cancel = true;
    }
}
```
```

There is the second way to return an exit code from your WPF app by explicitly calling Application.Current.Shutdown() method, you can pass an exit code value during that call.

Note: To return an exit code from your WPF app, you can use this.Close() method in window except main application window

Here is demo of calling the Application.Current.Shutdown() method from the WPF window (SignIn window) for confirmation with user before quit application.

### buttonCancel_Click - Application.Current.Shutdown

```
private void buttonCancel_Click(object sender, RoutedEventArgs e)
{
    if (MessageBox.Show("Are you sure to exit?", "XOKR",
    MessageBoxButton.YesNo, MessageBoxImage.Question,
    MessageBoxResult.Yes) == MessageBoxResult.Yes)
    {
        // do something before exit
        Application.Current.Shutdown();
    }
    else
    {
        // do something before close
        this.Close();
    }
}
```

Note: the links below are provided for further information of Application.Current.Shutdown: https://docs.microsoft.com/en-us/dotnet/api/system.windows.application.shutdown?view=netframework-4.7.2

Now, confirmation box will display when you click on Cancel button from SignIn window.
