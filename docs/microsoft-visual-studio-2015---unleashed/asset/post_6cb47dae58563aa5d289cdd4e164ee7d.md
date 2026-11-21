
private static ViewModel.MainViewModel viewModel = null;

/// <summary>
/// A static ViewModel used by the views to bind against.
/// </summary>
/// <returns>The MainViewModel object.</returns>
public static ViewModel.MainViewModel ViewModel
{
    get
    {
        //Delay creation of the view model until necessary
        if (viewModel == null)
            viewModel = new ViewModel.MainViewModel();

        return viewModel;
    }
}

<ListView x:Name="ListViewMeals"
    ItemsSource="{Binding Meals}"
    SelectionChanged="ListViewMeals_SelectionChanged"
    Tapped="ListViewMeals_Tapped" >
    <ListView.ItemTemplate>
        <DataTemplate>
            <StackPanel Margin="0,0,0,17">
                <TextBlock Text="{Binding DateString}"
                    TextWrapping="Wrap"
                    Style="{StaticResource ListViewItemTextBlockStyle}" />
                <TextBlock Text="{Binding Description}"
                    TextWrapping="Wrap"
                    Margin="12,-6,12,0"
                    Style="{StaticResource GroupHeaderTextBlockStyle}"
                    FontSize="14" />
            </StackPanel>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>

public MainPage ()
{
    this.InitializeComponent();

    this.NavigationCacheMode = NavigationCacheMode.Disabled;

    DataContext = App.ViewModel;
}

<Page.BottomAppBar>
    <CommandBar x:Name="BottomAppBar1" Padding="10, 0, 10, 0">
        <AppBarButton x:Name="AddButton"
            Icon="Add"
            Label="Add"
            Click="AddButton_Click" />
    </CommandBar>
</Page.BottomAppBar>

private void AddButton_Click(object sender, RoutedEventArgs e)
{
    Meal newMeal = new Meal();
    newMeal.Date = DateTime.Today;
    newMeal.Parties = 1;
    newMeal.TipPercent = .20;
    newMeal.SubTotal = 50.00;

    App.ViewModel.Meals.Add(newMeal);

    this.Frame.Navigate(typeof(MealPage), newMeal);
}

<TextBox x:Name="TextBoxTotal"
    Grid.Column="1"
    Grid.Row="2"
    VerticalAlignment="Center"
    Text="{Binding SubTotal}"/>

<Button x:Name="ButtonDownTip"
Grid.Row="4"
Grid.Column="0"
VerticalAlignment="Center"
HorizontalAlignment="Center"
FontSize="60"
Click="ButtonDownTip_Click">
</Button>

private void ButtonDownTip_Click(object sender, RoutedEventArgs e)
{
this.MealInstance.TipPercent = this.MealInstance.TipPercent - .05;
}

/// <summary>
/// Update the GrandTotal and PerPartyGrandTotal properties based on
/// changes to either subtotal or tip percent.
/// </summary>
private void ComputeGrandTotals()
{
    _grandTotal = _subTotal + (_subTotal * _tipPercent);
    _grandTotal = Math.Round(_grandTotal, 2);
    _perPartyGrandTotal = _grandTotal / _parties;
    _perPartyGrandTotal = Math.Round(_perPartyGrandTotal, 2);

    NotifyPropertyChanged("GrandTotal");
    NotifyPropertyChanged("PerPartyGrandTotal");
}

public double SubTotal
{
    get
    {
        return _subTotal;
    }
    set
    {
        if (value != _subTotal)
        {
            _subTotal = value;
            ComputeGrandTotals();
            NotifyPropertyChanged("SubTotal");
        }
    }
}

private void ListViewMeals_Tapped(object sender, TappedRoutedEventArgs e)
{
    //Cast selected item to Meal.
    Meal meal = (Meal)ListViewMeals.SelectedItem;
    this.Frame.Navigate(typeof(MealPage), meal);
}

protected override void OnNavigatedTo(NavigationEventArgs e)
{
    base.OnNavigatedTo(e);

    var mealInstance = e.Parameter as Meal;
    MealInstance = mealInstance;
    DataContext = MealInstance;
}

<Page
    x:Class="SplitTheTab.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:SplitTheTab"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

    <Grid x:Name="LayoutRoot" Background="Transparent">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
        </Grid.RowDefinitions>

        <!--TitlePanel contains the name of the application and page title-->
        <StackPanel Grid.Row="0"
            Margin="12,17,0,28">
            <TextBlock Text="SPLIT THE TAB"
                Style="{StaticResource TitleTextBlockStyle}" />
        </StackPanel>

        <!-- ContentPanel contains ListView and its data templates. -->
        <Grid x:Name="ContentPanel"
            Grid.Row="1"
            Margin="12,0,12,0">
            <ListView x:Name="ListViewMeals"
                ItemsSource="{Binding Meals}"
                Tapped="ListViewMeals_Tapped" >
                <ListView.ItemTemplate>
                    <DataTemplate>
                        <StackPanel Margin="0,0,0,17">
                            <TextBlock Text="{Binding DateString}"
                                TextWrapping="Wrap"
                                Style="{StaticResource ListViewItemTextBlockStyle}" />
                            <TextBlock Text="{Binding Description}"
                                TextWrapping="Wrap"
                                Margin="12,-6,12,0"
                                Style="{StaticResource GroupHeaderTextBlockStyle}"
                                FontSize="14" />
                        </StackPanel>
                    </DataTemplate>
                </ListView.ItemTemplate>
            </ListView>
        </Grid>
    </Grid>
</Page>

using System;
using Windows.ApplicationModel;
using Windows.ApplicationModel.Activation;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media.Animation;
using Windows.UI.Xaml.Navigation;

//The Blank Application template is documented at
//http://go.microsoft.com/fwlink/?LinkId=234227.

namespace SplitTheTab
{
    /// <summary>
    /// Provides application-specific behavior to supplement
    /// the default Application class.
    /// </summary>
    public sealed partial class App : Application
    {
#if WINDOWS_PHONE_APP
    private TransitionCollection transitions;
#endif
    private static ViewModel.MainViewModel viewModel = null;

// <summary>
// Initializes the singleton application object.
// This is the first line of authored code
// executed, and as such is the logical equivalent of
// main() or WinMain().
// </summary>
public App()
{
    this.InitializeComponent();
    this.Suspending += this.OnSuspending;
}

// <summary>
// A static ViewModel used by the views to bind against.
// </summary>
// <returns>The MainViewModel object.</returns>
public static ViewModel.MainViewModel ViewModel
{
    get
    {
        // Delay creation of the view model until necessary
        if (viewModel == null)
            viewModel = new ViewModel.MainViewModel();
        return viewModel;
    }
}

/// <summary>
/// Invoked when the application is launched normally by the end user.
/// Other entry points will be used when the application is launched
/// to open a specific file, to display search results, and so forth.
/// </summary>
/// <param name="e">Details about the launch request and process.</param>
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
#if DEBUG
    if (System.Diagnostics.Debugger.IsAttached)
    {
        this.DebugSettings.EnableFrameRateCounter = true;
    }
#endif

Frame rootFrame = Window.Current.Content as Frame;

// Do not repeat app initialization when the window already has
// content; just ensure that the window is active.
if (rootFrame == null)
{
    // Create a frame to act as the navigation context and
    // navigate to the first page.
    rootFrame = new Frame();

    // TODO: Change this value to a cache size that is appropriate
    // for your application.
    rootFrame.CacheSize = 1;
}
}
