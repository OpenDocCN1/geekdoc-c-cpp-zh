

一些 Microsoft 应用包含这样的按钮；Microsoft Edge 将“后退”和“前进”按钮放在左上角位置。当同时存在“前进”按钮时，附近设置“后退”按钮是合理的。使用 Windows 10 时，你可以使用系统“后退”按钮。

取决于应用是在桌面模式还是平板模式下运行，“后退”按钮位于不同的位置。要启用此“后退”按钮，你需要将 SystemNavigationManager 的 AppViewBackButtonVisibility 设置为 AppViewBackButtonVisibility，当属性 Frame.CanGoBack 返回 true 时，如下面的代码所示（代码文件 NavigationPage.cs）：

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    NavigationMode = e.NavigationMode;
    SystemNavigationManager.GetForCurrentView().AppViewBackButtonVisibility =
        Frame.CanGoBack ? AppViewBackButtonVisibility.Visible :
        AppViewBackButtonVisibility.Collapsed;
    base.OnNavigatedTo(e);
}
```

接下来，你使用 SystemNavigationManager 类的 BackRequested 事件。对 BackRequested 事件的响应可以针对整个应用全局执行，如下所示。如果你只需要在少数几个页面中使用此功能，也可以将此代码放在页面的 OnNavigatedTo 方法中（代码文件 PageNavigation/Page.xaml.cs）：

```
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    //...
    SystemNavigationManager.GetForCurrentView().BackRequested +=
        App_BackRequested;
    Window.Current.Activate();
}
```

处理器方法 App_BackRequested 在框架对象上调用 GoBack 方法（代码文件 PageNavigation/Page_app.xaml.cs）：

```
private void App_BackRequested(object sender, BackRequestedEventArgs e)
{
    Frame rootFrame = Window.Current.Content as Frame;
    if (rootFrame == null) return;
    if (!rootFrame.CanGoBack && e.Handled == false)
    {
        e.Handled = true;
        rootFrame.GoBack();
    }
}
```

在桌面模式下运行应用时，你可以在顶部边框的左角看到“后退”按钮（参见图 33-25）。在应用运行于平板模式的情况下，边框不可见，但“后退”按钮显示在底部边框上的 Windows 按钮旁边（参见图 33-26）。这是应用的新“后退”按钮。在应用中无法导航的情况下，用户点按“后退”按钮时会导航回之前的应用。

## 中心

你还可以允许用户使用中心控件在单个页面内的内容之间导航。使用此控件的一个示例是，如果你想将图片作为应用的入口点，并在用户滚动时显示更多信息（参见图 33-27，来自 Microsoft Store 的“图片搜索”应用）。

![](img/f39ef1cbdb002552be11a83e02969baf_1206_0.png)

### 图 33-25

![](img/f39ef1cbdb002552be11a83e02969baf_1206_1.png)

### 图 33-26

![](img/f39ef1cbdb002552be11a83e02969baf_1206_2.png)

### 图 33-27

使用中心控件，你可以定义多个部分。每个部分都有标题和内容。你还可以使标题可点击——例如，以导航到详细信息页面。以下代码示例定义了一个中心控件，你可以单击其中第 2 部分和第 3 部分的标题。当你单击部分标题时，将调用分配给中心控件 SectionHeaderClick 事件的方法。每个部分由标题和一些内容组成。部分的内容由 DataTemplate 定义（代码文件 NavigationControls/HubPage.xaml）：

```
<Hub Background="{ThemeResource ApplicationPageBackgroundThemeBrush}"
     SectionHeaderClick="x:Bind OnHeaderClick">
    <Hub.Header>
        <StackPanel Orientation="Horizontal">
            <TextBlock Hub:Header.Text="Info"/>
            <TextBlock Text="{x:Bind Info, Mode=TwoWay}" />
        </StackPanel>
    </Hub.Header>
    <HubSection Width="400" Background="LightBlue" Tag="Section 1">
        <HubSection.Header>
            <TextBlock>Section 1 Header</TextBlock>
        </HubSection.Header>
        <DataTemplate>
            <TextBlock>Section 1</TextBlock>
        </DataTemplate>
    </HubSection>
    <HubSection Width="300" Background="LightGreen" IsHeaderInteractive="True"
               Tag="Section 2">
        <HubSection.Header>
            <TextBlock>Section 2 Header</TextBlock>
        </HubSection.Header>
        <DataTemplate>
            <TextBlock>Section 2</TextBlock>
        </DataTemplate>
    </HubSection>
    <HubSection Width="300" Background="LightGoldenrodYellow"
               IsHeaderInteractive="True" Tag="Section 3">
        <HubSection.Header>
            <TextBlock>Section 3 Header</TextBlock>
        </HubSection.Header>
        <DataTemplate>
            <TextBlock>Section 3</TextBlock>
        </DataTemplate>
    </HubSection>
</Hub>
```

当你单击标题部分时，Info 依赖属性将被赋予 Tag 属性的值。Info 属性反过来在中心控件的标题中进行绑定（代码文件 NavigationControls/HubPage.xaml.cs）：

```
public void OnHeaderClick(object sender, HubSectionHeaderClickEventArgs e)
{
    Info = e.Section.Tag as string;
}

public string Info
{
    get => (string)GetValue(InfoProperty);
    set => SetValue(InfoProperty, value);
}

public static readonly DependencyProperty InfoProperty =
    DependencyProperty.Register("Info", typeof(string), typeof(HubPage),
    new PropertyMetadata(string.Empty));
```

运行应用时，你可以看到多个中心部分（参见图 33-28），在第 2 部分和第 3 部分中带有“查看更多”链接，因为在这些部分中 IsHeaderInteractive 设置为 true。当然，你可以创建自定义中心模板，为标题提供不同的外观。

![](img/f39ef1cbdb002552be11a83e02969baf_1208_0.png)

### 图 33-28

注意 创建自定义模板在第 35 章中有说明。

## 枢轴

你可以使用枢轴控件为导航创建类似枢轴的外观。枢轴控件可以包含多个枢轴项控件。每个项控件都有标题和内容。枢轴本身包含左侧和右侧标题。示例代码填充了右侧标题（代码文件 NavigationControls/PivotPage.xaml）：

```
<Pivot Title="Pivot Sample"
       Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <Pivot.RightHeader>
        <StackPanel>
            <TextBlock>Right Header</TextBlock>
            <TextBlock>Right Header</TextBlock>
        </StackPanel>
    </Pivot.RightHeader>
    <PivotItem>
        <PivotItem.Header>Header Pivot 1</PivotItem.Header>
        <PivotItem.LeftHeader>Pivot 1 Content</PivotItem.LeftHeader>
        <TextBlock>Pivot 1 Content</TextBlock>
    </PivotItem>
    <PivotItem>
        <PivotItem.Header>Header Pivot 2</PivotItem.Header>
        <TextBlock>Pivot 2 Content</TextBlock>
    </PivotItem>
    <PivotItem>
        <PivotItem.Header>Header Pivot 3</PivotItem.Header>
        <TextBlock>Pivot 3 Content</TextBlock>
    </PivotItem>
    <PivotItem>
        <PivotItem.Header>Header Pivot 4</PivotItem.Header>
        <TextBlock>Pivot 4 Content</TextBlock>
    </PivotItem>
</Pivot>
```

运行应用程序时，你可以看到枢轴控件（参见图 33-29）。右侧标题始终在右侧可见。单击其中一个标题以查看项的内容。

![](img/f39ef1cbdb002552be11a83e02969baf_1209_0.png)

### 图 33-29

如果所有标题都无法适应屏幕，用户可以滚动。使用鼠标进行导航时，你可以看到如图 33-30 所示左右两侧的箭头。

![](img/f39ef1cbdb002552be11a83e02969baf_1209_1.png)

### 图 33-30

## 导航视图

Windows 10 应用程序通常将拆分视图控件与汉堡按钮一起使用。汉堡按钮用于打开菜单列表。菜单仅显示图标，或者在有更多空间时显示图标和文本。为了安排内容和菜单的空间，拆分视图控件便派上用场。拆分视图为窗格和内容提供空间，窗格通常包含菜单项。窗格可以有小和大两种尺寸，可根据可用屏幕尺寸进行配置。

