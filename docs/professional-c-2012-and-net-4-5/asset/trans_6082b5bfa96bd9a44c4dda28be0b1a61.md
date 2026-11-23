

离开主页面的一种方法是单击应用栏中的 Add 按钮。此按钮的 Click 事件与 OnAddMenuCard 处理程序方法（代码文件 MainPage.xaml.cs）相关联，其中执行了到 AddMenuCardPage 的简单导航。

```csharp
private void OnAddMenuCard(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(AddMenuCardPage));
}
```

页面通常有一个后退按钮（请参阅图 38-9）。此按钮的 XAML 代码如下代码片段所示（代码文件 MainPage.xaml）。此按钮的 Click 事件与 GoBack 方法相关联。默认生成的代码不在代码隐藏文件中包含该方法；相反，它在基类 LayoutAwarePage 中实现。IsEnabled 属性绑定到 Frame 的 CanGoBack 属性。按钮的外观由 BackButtonStyle 定义：

```xaml
<Button x:Name="backButton" Click="GoBack"
    IsEnabled="{Binding Frame.CanGoBack, ElementName=pageRoot}"
    Style="{StaticResource BackButtonStyle}"/>
```

通常人们会期望在 CanGoBack 设置为 false 时禁用按钮。但是，由于样式的定义方式（代码文件 Common/StandardStyles.xaml），按钮根本不可见。使用 BackButtonStyle，定义了一个可视状态，它将按钮外部元素（RootGrid）的 Visibility 属性更改为 Collapsed，从而使按钮在未启用时不可见：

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

通过 GoBack 方法的实现（代码文件 MainMenuCard/Common/LayoutAwarePage.cs），仅调用 Frame 的 GoBack 方法——如果允许 GoBack：

```csharp
protected virtual void GoBack(object sender, RoutedEventArgs e)
{
    // Use the navigation frame to return to the previous page
    if (this.Frame != null && this.Frame.CanGoBack) this.Frame.GoBack();
}
```

离开 MainPage 的另一种方式是单击 GridView 控件中的某个项。在此，ItemClick 事件分配给处理程序方法 OnMenuCardClick，如以下代码片段所示（代码文件 MainPage.xaml.cs）。导航被发送到 MenuItemsPage。数据通过 Navigate 方法的第二个参数传递。e.ClickedItem 表示绑定到 GridView 的 MenuCard 实例：

```csharp
private void OnMenuCardClick(object sender, ItemClickEventArgs e)
{
    Frame.Navigate(typeof(MenuItemsPage), e.ClickedItem);
}
```

## 布局更改

Windows 8 应用必须支持不同的尺寸和布局。应用程序可以以水平或垂直显示占据全屏，也可以仅占据屏幕的一部分。Windows 8 还支持分屏模式，其中一个应用被 snapped。用户可以通过从屏幕左边缘向左滑动来选择 snapped 模式，将应用 snapped 到可用空间的有限部分。

Windows 8 设备的最低分辨率为 1024 × 768。要使用 snapped 模式，最低分辨率为 1366 × 768。支持其他值，您可以在不需要拥有支持所有最高分辨率的显示器的情况下测试应用程序的外观。

使用 Visual Studio 模拟器，您可以轻松检查不同分辨率下的应用程序外观。图 38-11 显示了分辨率设置为 2560 × 1440 像素的应用程序。在此，网格切换为两行而不是一行。

![](img/9fdff676649c44eb6299d9627f96c2c3_1254_0.png)

图 38-11

您可以使用静态属性 ApplicationView.Value 读取当前布局。该属性返回 ApplicationViewState 枚举的一个值。可能的值为 FullScreenLandscape、Filled、Snapped 和 FullScreenPortrait。

基类 LayoutAwarePage 为不同布局提供支持。使用 LayoutAwarePage 类（代码文件 MenuCard/Common/LayoutAwarePage.cs），方法 StartLayoutUpdates 被添加到页面的 Loaded 事件，因此在页面加载时被调用。通过该实现，sender 被添加到 _layoutAwareControls 集合中（默认情况下它只是 page），并将可视状态设置为 ApplicationViewState 枚举返回的值。方法 DetermineVisualState 仅返回枚举的字符串表示：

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

将 WindowSizeChanged 方法（代码文件 MenuCard/Common/LayoutAwarePage.cs）附加到 SizeChanged 事件后，每次布局更改时都会调用该方法。该方法反过来调用 InvalidateVisualState 方法，其中使用 VisualStateManager 更改控件的状态：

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

现在只需定义两种不同的外观。MainPage（代码文件 MainPage.xaml）定义了一个 GridView 和一个 ListView。GridView 用于大多数布局模式，ListView 仅在 snapped 模式下使用。ListView 的 visibility 属性默认设置为 collapsed。此属性随 snapped 模式动态更改。这些控件使用的项模板不同。GridView 使用资源键为 MenuCardItemTemplate 的项模板，而 ListView 使用 MenuCardItemSnappedTemplate。否则，设置相似。两个控件绑定到相同的数据，并在单击项时调用相同的事件处理程序：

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

布局的最后必要更改是修改 ListView 和 GridView 控件的 visibility 属性。这是通过 XAML 代码中的 VisualState 定义完成的（代码文件 MainPage.xaml）。对于名为 FullScreenLandscape 和 Filled 的视图状态，仅使用默认设置。在 FullScreenPortrait 纵向模式下，会更改 itemGridView 的 Padding 属性。在 snapped 模式下，itemListView 的 Visibility 属性设置为 Visible，而 itemGridView 设置为 Collapsed：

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

