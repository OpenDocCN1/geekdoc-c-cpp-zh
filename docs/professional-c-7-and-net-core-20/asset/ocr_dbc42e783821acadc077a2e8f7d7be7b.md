NOTE The application can implement one or more activation contracts and then can be activated with one of these. An example of such a contract is share. With this contract, the user can share some data from another application and start a Windows app by using it as a share target. Implementing the share contract is shown later in this chapter in the “Sharing Data” section.

# Navigation Between Pages

The sample application for demonstrating the life cycle of Windows apps (ApplicationLifetime) is started with the Blank App template. After creating the project, you add the pages Page1 and Page2 to implement navigation between the pages.

To the MainPage, you add two Button controls for navigation to Page1 and Page2 and two TextBox controls to allow passing data with the navigation (code file ApplicationLifetime/MainPage.xaml):

```
<Button Content="Page 1" Click="[x:Bind GotoPage1, Mode=OneTime]"
    Grid.Row="1" />
<TextBox Header="Parameter 1" Text="{x:Bind Parameter1, Mode=TwoWay}"
    Grid.Row="2" Grid.Column="1" />
<Button Content="Page 2" Click="[x:Bind GotoPage2, Mode=OneTime]"
    Grid.Row="2" />
<TextBox Header="Parameter 2" Text="{x:Bind Parameter2, Mode=TwoWay}"
    Grid.Row="2" Grid.Column="1" />
```

The code-behind file contains the event handler with navigation code to Page1 and Page2 and properties for the parameters (code file ApplicationLifetime/MainPage.xaml.cs):

```
public void GotoPage1() =>
    Frame.Navigate(typeof(Page1), Parameter1);

public string Parameter1 { get; set; }

public void GotoPage2() =>
    Frame.Navigate(typeof(Page2), Parameter2);

public string Parameter2 { get; set; }
```

The UI elements for Page1 show the data that is received on navigating to this page, a Button to allow the user to navigate to Page2, and a TextBox to allow the user to enter some state information that should be saved when the app is terminated (code file ApplicationLifetime/Page1.xaml):

```
<TextBlock Text="Page 1" Style="{StaticResource HeaderTextBlockStyle}" />
<TextBlock Text="Mode: [x:Bind NavigationMode, Mode=OneTime]" />
    Style="{StaticResource SubheaderTextBlockStyle}" />
<TextBox Grid.Row="2" Text="{x:Bind Parameter1, Mode=TwoWay}" />
<TextBox Grid.Row="3" Content="Navigate to Page 2" />
<Button Grid.Row="3" Content="Navigate to Page 2" />
Clicks={x:Bind GotoPage2, Mode=OneTime}" />
<TextBlock Text="Session State" Style="{StaticResource ...}" />
<TextBox Header="Session State" Mode=TwoWay}" />
<Text="{x:Bind Data.Session2, Mode=TwoWay}" />
```

Like the MainPage, the navigation code for Page1 defines an auto-implemented property for the data that is passed with the navigation and an event handler implementation for navigating to Page2 (code file ApplicationLifetime/Page1.xaml.cs):

```
public void GotoPage2() => Frame.Navigate(typeof(Page2), Parameter1);
public string Parameter1 { get; set; }
```