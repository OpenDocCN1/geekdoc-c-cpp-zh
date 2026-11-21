
```csharp
if (e.PreviousExecutionState ==
    ApplicationExecutionState.Terminated)
{
    //TODO: Load state from previously suspended
    //application.
}

//Place the frame in the current window.
Window.Current.Content = rootFrame;
}

if (rootFrame.Content == null)
{
#if WINDOWS_PHONE_APP
    //Removes the turnstile navigation for startup.
    if (rootFrame.ContentTransitions != null)
    {
        this.transitions = new TransitionCollection();
        foreach (var c in rootFrame.ContentTransitions)
        {
            this.transitions.Add(c);
        }
    }
}
```

```csharp
rootFrame.ContentTransitions = null;
rootFrame.Navigated += this.RootFrame_FirstNavigated;
#endif
//When the navigation stack isn't restored navigate to the
//first page,
//configuring the new page by passing required information
//as a navigation parameter.
if (!rootFrame.Navigate(typeof(MainPage),
    e.Arguments))
{
    throw new
    Exception("Failed to create initial page");
}
//Ensure the current window is active.
Window.Current.Activate();
}
```

```csharp
#if WINDOWS_PHONE_APP
    /// <summary>
    /// Restores the content transitions after the app has launched.
    /// </summary>
    /// <param name="sender">The object where the handler is attached.</param>
    /// <param name="e">Details about the navigation event.</param>
    private void RootFrame_FirstNavigated(object sender, NavigationEventArgs e)
    {
        var rootFrame = sender as Frame;
        rootFrame.ContentTransitions =
            new TransitionCollection() { new NavigationThemeTransition() };
        rootFrame.Navigated -= this.RootFrame_FirstNavigated;
    }
#endif
private void OnSuspending(object sender, SuspendingEventArgs e)
{
    var deferral = e.SuspendingOperation.GetDeferral();

    // TODO: Save application state and stop any background activity.
    deferral.Complete();
}
}
}
```

```xml
<Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
```

```xml
<GridView x:Name="GridViewMeals"
    Grid.Column="0"
    ItemsSource="{Binding Meals}"
    Tapped="GridViewMeals_Tapped" >
<GridView.ItemTemplate>
<DataTemplate>
<Grid HorizontalAlignment="Stretch">
    <Grid.RowDefinitions>
        <RowDefinition Height="auto"/>
        <RowDefinition Height="auto"/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="250" />
    </Grid.ColumnDefinitions>
    <TextBlock Text="{Binding DateString}"
        Grid.Row="0"
        TextWrapping="Wrap"
        HorizontalAlignment="Left"
        Style="{StaticResource HeaderTextBlockStyle}"
        FontSize="32" />
    <TextBlock Text="{Binding Description}"
        Grid.Row="1"
        TextWrapping="Wrap"
        HorizontalAlignment="Left"
        Margin="12,-6,12,0"
        Style="{StaticResource SubtitleTextBlockStyle}"
        FontSize="14" />
</Grid>
</DataTemplate>
</GridView.ItemTemplate>
</GridView>
```

```xml
<Border x:Name="DetailsPaneBorder"
Width="450"
Background="White"
Grid.Column="1"
>
```

```csharp
private Meal _mealInstance;

public Meal MealInstance
{
    get { return _mealInstance; }
    set { _mealInstance = value; }
}
```

```csharp
//Cast selected item to Meal.
Meal MealInstance = (Meal)GridViewMeals.SelectedItem;
this.DetailsPaneBorder.DataContext = MealInstance;
```

```xml
<Page
    x:Class="SplitTheTab.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:SplitTheTab"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    >

    <Page.Resources>
        <local:DateTimeToDateTimeOffsetConverter
            x:Key="DateTimeToDateTimeOffsetConverter" />
    </Page.Resources>

    <Page.BottomAppBar>
        <CommandBar x:Name="BottomAppBar1" Padding="10, 0, 10, 0">
            <AppBarButton x:Name="AddButton"
                Icon="Add"
                Label="Add"
                Click="AddButton_Click" />
        </CommandBar>
    </Page.BottomAppBar>

    <Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="Auto" />
        </Grid.ColumnDefinitions>
```

```xml
<GridView x:Name="GridViewMeals"
    Grid.Column="0"
    ItemsSource="{Binding Meals}"
    Tapped="GridViewMeals_Tapped" >
    <GridView.ItemTemplate>
        <DataTemplate>
            <Grid HorizontalAlignment="Stretch">
                <Grid.RowDefinitions>
                    <RowDefinition Height="auto" />
                    <RowDefinition Height="auto" />
                </Grid.RowDefinitions>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="250" />
                </Grid.ColumnDefinitions>
                <TextBlock Text="{Binding DateString}"
                    Grid.Row="0"
                    TextWrapping="Wrap"
                    HorizontalAlignment="Left"
                    Style="{StaticResource HeaderTextBlockStyle}"
                    FontSize="32" />
                <TextBlock Text="{Binding Description}"
                    Grid.Row="1"
                    TextWrapping="Wrap"
                    HorizontalAlignment="Left"
                    Margin="12,-6,12,0"
                    Style="{StaticResource SubtitleTextBlockStyle}"
                    FontSize="14" />
</Grid>
    </DataTemplate>
</GridView.ItemTemplate>
</GridView>

<Border x:Name="DetailsPaneBorder"
        Width="450"
        Background="White"
        Grid.Column="1">
    <Grid Margin="20,0,20,0">
        <Grid.ColumnDefinitions>
            <ColumnDefinition />
            <ColumnDefinition />
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <Grid.RowDefinitions>
            <RowDefinition Height="15" />
            <RowDefinition Height="Auto" />
            <!-- Date -->
            <RowDefinition Height="Auto" />
            <!-- Sub Total -->
            <RowDefinition Height="Auto" />
```

```xml
<!-- Tip -->
<RowDefinition />
<!-- Tip -->
<RowDefinition Height="Auto" />
<!-- Parties -->
<RowDefinition />
<!-- Parties -->
<RowDefinition />
<!-- Final totals -->
</Grid.RowDefinitions>

<StackPanel Grid.Row="0" Margin="12,17,0,28">
<TextBlock Text="SPLIT THE TAB"
Style="{StaticResource TitleTextBlockStyle}" />
</StackPanel>

<!-- Date -->
<DatePicker x:Name="DatePickerMeal"
Header="Date:"
Grid.Column="0"
Grid.ColumnSpan="3"
Grid.Row="1"
VerticalAlignment="Center"
Foreground="Black"
BorderBrush="Black"
Date="{Binding Date,
Converter={StaticResource
DateTimeToDateTimeOffsetConverter}, Mode=TwoWay}" />
```

```xml
<!-- Sub Total -->
<TextBlock Text="Total:"
    Grid.Row="2"
    Grid.Column="0"
    Style="{StaticResource TitleTextBlockStyle}"
    VerticalAlignment="Center"
    Foreground="Black" />
<TextBox x:Name="TextBoxTotal"
    Grid.Column="1"
    Grid.Row="2"
    VerticalAlignment="Center"
    Text="{Binding SubTotal}"
    Foreground="Black" />

<TextBlock Grid.Row="3"
    Style="{StaticResource BodyTextBlockStyle}"
    Text="Tip:"
    Margin="0,15,0,0"
    Foreground="Black" />
```

```xml
<!-- Tip -->
<Button x:Name="ButtonDownTip"
    Grid.Row="4"
    Grid.Column="0"
    VerticalAlignment="Center"
    HorizontalAlignment="Center"
    FontSize="60"
    Click="ButtonDownTip_Click"
    Foreground="Black"
    BorderBrush="Black" />
<TextBlock x:Name="TextBlockTip"
    Grid.Column="1" Grid.Row="4"
    VerticalAlignment="Center"
    HorizontalAlignment="Center"
    Style="{StaticResource HeaderTextBlockStyle}"
    Text="{Binding TipPercentString}"
    Foreground="Black" />
```
