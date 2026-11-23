
One way to navigate away from the main page is by clicking the Add button in the app bar. This button has the Click event associated with the OnAddMenuCard handler method (code file MainPage.xaml.cs) where a simple navigation to the AddMenuCardPage is done.

```csharp
private void OnAddMenuCard(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(AddMenuCardPage));
}
```

The pages usually have a back button (refer to Figure 38-9). The XAML code for this button is shown in the following code snippet (code file MainPage.xaml). This button has the Click event associated with the GoBack method. The default generated code does not contain the method in the code-behind file; instead, it is implemented in the base class LayoutAwarePage. The IsEnabled property is bound to the CanGoBack property of the Frame. The look of the button is defined by the BackButtonStyle:

```xaml
<Button x:Name="backButton" Click="GoBack"
    IsEnabled="{Binding Frame.CanGoBack, ElementName=pageRoot}"
    Style="{StaticResource BackButtonStyle}"/>
```

Usually one would expect to have the button disabled when CanGoBack is set to false. However, the button is not visible at all because of how it is defined by the style (code file Common/StandardStyles.xaml). With the BackButtonStyle, a visual state is defined that changes the Visibility property of the outer element of the button (RootGrid) to Collapsed, making the button invisible if it is not enabled:

```xaml
<VisualState x:Name="Disabled">
    <Storyboard>
        <ObjectAnimationUsingKeyFrames Storyboard.TargetName="RootGrid"
            Storyboard.TargetProperty="Visibility">
            <DiscreteObjectKeyFrame KeyTime="0" Value="Collapsed"/>
        </ObjectAnimationUsingKeyFrames>
    </Storyboard>
</VisualState>
```

With the implementation of the GoBack method (code file MainMenuCard/Common/LayoutAwarePage.cs) only the GoBack method of the Frame is invoked—if GoBack is allowed:

```csharp
protected virtual void GoBack(object sender, RoutedEventArgs e)
{
    // Use the navigation frame to return to the previous page
    if (this.Frame != null && this.Frame.CanGoBack) this.Frame.GoBack();
}
```

Another way to navigate away from the MainPage can occur by clicking within an item of the GridView control. Here, the ItemClick event is assigned to the handler method OnMenuCardClick, which is shown in the following code snippet (code file MainPage.xaml.cs). Navigation is sent to a MenuItemsPage. Data is passed with the second parameter of the Navigate method. e.ClickedItem represents a MenuCard instance that is bound to the GridView:

```csharp
private void OnMenuCardClick(object sender, ItemClickEventArgs e)
{
    Frame.Navigate(typeof(MenuItemsPage), e.ClickedItem);
}
```

## LAYOUT CHANGES

A Windows 8 app must support different sizes and layouts. An application can occupy the full screen with a horizontal or vertical display, or it can occupy just a part of the screen. Windows 8 also supports a split-screen mode where one app is snapped. Users can select a snapped mode by swiping from the left edge of the screen, snapping the application to a limited part of the available space.

The minimum resolution for Windows 8 devices is 1024 × 768. To use snapped mode, the minimum resolution is 1366 × 768. Other values are supported, and you can test the look of your application without the need to have monitors supporting all the highest resolution.

Using the Visual Studio simulator you can easily check the look of the application with different resolutions. Figure 38-11 shows the application with a resolution setting of 2560 × 1440 pixels. Here, the grid switches to two rows instead of one.

![](img/9fdff676649c44eb6299d9627f96c2c3_1254_0.png)

FIGURE 38-11

You can read the current layout with the static property ApplicationView.Value. This property returns a value of an ApplicationViewState enumeration. The possible values are FullScreenLandscape, Filled, Snapped, and FullScreenPortrait.

The base class LayoutAwarePage offers support for different layouts. With the LayoutAwarePage class (code file MenuCard/Common/LayoutAwarePage.cs), the method StartLayoutUpdates is added to the Loaded event of the page and thus invoked on loading of the page. With the implementation, the sender is added to the _layoutAwareControls collection (by default it's just page), and sets the visual state to the value returned from the ApplicationViewState enumeration. The method DetermineVisualState just returns a string representation of the enumeration:

```csharp
public void StartLayoutUpdates(object sender, RoutedEventArgs e)
{
    var control = sender as Control;
    if (control == null) return;
    if (this._layoutAwareControls == null)
    {
        // Start listening to view state changes when there are controls
        // interested in updates
        Window.Current.SizeChanged += this.WindowSizeChanged;
        this._layoutAwareControls = new List<Control>();
    }
    this._layoutAwareControls.Add(control);
    // Set the initial visual state of the control
    VisualStateManager.GoToState(control, DetermineVisualState(ApplicationView.Value, false));
}
```

After attaching the WindowSizeChanged method (code file MenuCard/Common/LayoutAwarePage.cs) to the SizeChanged event, every time the layout changes the method is invoked. This method in turn invokes the InvalidateVisualState method, where the state of the control is changed using the VisualStateManager:

```csharp
private void WindowSizeChanged(object sender, WindowSizeChangedEventArgs e)
{
    this.InvalidateVisualState();
}
public void InvalidateVisualState()
{
    if (this._layoutAwareControls != null)
    {
        string visualState = DetermineVisualState(ApplicationView.Value);
        foreach (var layoutAwareControl in this._layoutAwareControls)
        {
            VisualStateManager.GoToState(layoutAwareControl, visualState, false);
        }
    }
}
```

Now just two different looks need to be defined. The MainPage (code file MainPage.xaml) defines a GridView and a ListView. The GridView is used with most layout modes, the ListView only in snapped mode. The ListView has the visibility property set to collapsed by default. This property changes dynamically with the snapped mode. The item templates that are used by these controls are different. The GridView uses the item template with the resource key MenuCardItemTemplate, whereas the ListView uses MenuCardItemSnappedTemplate. Otherwise, the settings are similar. Both controls bind to the same data and invoke the same event handler on clicking of the items:

```xaml
<GridView x:Name="ItemGridView"
    AutomationProperties.AutomationId="ItemsGridView"
    AutomationProperties.Name="Items"
    TabIndex="1"
    Grid.Row="1"
    Margin="0,-10,0,0"
    Padding="116,0,116,46"
    ItemsSource="{Binding Source={StaticResource ItemsViewSource}}"
    ItemTemplate="{StaticResource MenuCardItemTemplate}"
    IsItemClickEnabled="True"
    ItemClick="OnMenuCardClick"/>
<ListView x:Name="ItemListView"
    AutomationProperties.AutomationId="ItemsListView"
    AutomationProperties.Name="Items"
    TabIndex="11"
    Grid.Row="1"
    Visibility="Collapsed"
    Margin="10,0,0,0"
    Padding="10,0,0,60"
    ItemsSource="{Binding Source={StaticResource ItemsViewSource}}"
    ItemTemplate="{StaticResource MenuCardItemSnappedTemplate}"
    IsItemClickEnabled="True"
    ItemClick="OnMenuCardClick"/>
```

The last necessary change to the layout is modifying the visibility properties of the ListView and the GridView controls. This is done with the VisualState definitions in the XAML code (code file MainPage.xaml). For the view states named FullScreenLandscape and Filled, only the default settings are used. In portrait mode with FullScreenPortrait, the Padding property of the itemGridView is changed. With the snapped mode, the Visibility property of the itemListView is set to Visible, and with the itemGridView it is set to Collapsed:

```xaml
<VisualStateManager.VisualStateGroups>
    <VisualStateGroup x:Name="ApplicationViewStates">
        <!-- -- Visual states reflect the application's view state -->
        <VisualState x:Name="FullScreenLandscape"/>
        <VisualState x:Name="Filled"/>
        <!-- -- The entire page respects the narrower 100-pixel margin convention for portrait -->
        <VisualState x:Name="FullScreenPortrait">
            <Storyboard>
                <ObjectAnimationUsingKeyFrames Storyboard.TargetName="backButton" Storyboard.TargetProperty="Style">
                    <DiscreteObjectKeyFrame KeyTime="0" Value="{StaticResource PortraitBackButtonStyle}"/>
                </ObjectAnimationUsingKeyFrames>
                <ObjectAnimationUsingKeyFrames Storyboard.TargetName="itemGridView" Storyboard.TargetProperty="Padding">
                    <DiscreteObjectKeyFrame KeyTime="0" Value="96,0,86,56"/>
                </ObjectAnimationUsingKeyFrames>
            </Storyboard>
        </VisualState>
        <!-- The back button and title have different styles when snapped, and the list representation is substituted for the grid displayed in all other view states -->
        <VisualState x:Name="Snapped">
            <Storyboard>
                <ObjectAnimationUsingKeyFrames Storyboard.TargetName="backButton" Storyboard.TargetProperty="Style">
                    <DiscreteObjectKeyFrame KeyTime="0" Value="{StaticResource SnappedBackButtonStyle}"/>
                </ObjectAnimationUsingKeyFrames>
                <ObjectAnimationUsingKeyFrames Storyboard.TargetName="pageTitle" Storyboard.TargetProperty="Style">
                    <DiscreteObjectKeyFrame KeyTime="0" Value="{StaticResource SnappedPageHeaderTextStyle}"/>
                </ObjectAnimationUsingKeyFrames>
            </Storyboard>
            <ObjectAnimationUsingKeyFrames Storyboard.TargetName="itemListView" Storyboard.TargetProperty="Visibility">
                <DiscreteObjectKeyFrame KeyTime="0" Value="Visible"/>
            </ObjectAnimationUsingKeyFrames>
            <ObjectAnimationUsingKeyFrames Storyboard.TargetName="itemGridView" Storyboard.TargetProperty="Visibility">
                <DiscreteObjectKeyFrame KeyTime="0" Value="Collapsed"/>
            </ObjectAnimationUsingKeyFrames>
        </VisualState>
    </VisualStateGroup>
</VisualStateManager.VisualStateGroups>
