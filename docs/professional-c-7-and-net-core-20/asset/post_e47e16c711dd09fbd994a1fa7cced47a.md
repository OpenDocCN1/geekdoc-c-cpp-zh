
Value="{LastNameLabel}" />
    <Setter Target="Image.(RelativePanel.Below)" Value="LastNameText" />
    <Setter Target="Image.(RelativePanel.AlignHorizontalCenterWith)" Value="LastNameText" />
</VisualState.Setters>
</VisualState>
<VisualState x:Name="NarrowState">
    <VisualState.StateTriggers>
        <AdaptiveTrigger MinWindowWidth="320" />
    </VisualState.StateTriggers>
    <VisualState.Setters>
        <Setter Target="LastNameText.(RelativePanel.Below)" Value="FirstNameLabel" />
        <Setter Target="FirstNameLabel.(RelativePanel.Below)" Value="FirstNameText" />
        <Setter Target="LastNameLabel.(RelativePanel.Below)" Value="FirstNameText" />
        <Setter Target="LastNameText.(RelativePanel.Below)" Value="LastNameLabel" />
        <Setter Target="Image.(RelativePanel.Below)" Value="LastNameText" />
        <Setter Target="OptionalImage.Visibility" Value="Collapsed" />
    </VisualState.Setters>
</VisualState>
</VisualStateManager.VisualStateGroups>

You can establish the minimum window width needed by the application by setting the SetPreferredMinSize with the ApplicationView class (code file LayoutSamples/app.xaml.cs):

```csharp
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    ApplicationView.GetForCurrentView().SetPreferredMinSize(
        new Size { Width = 320, Height = 300 });
    ...
}
```

When you run the application, you can see different layout arrangements with the smallest width (see Figure 33-41), a medium width (see Figure 33-42), and the maximum width (see Figure 33-43).

![](img/f39ef1cbdb002552be11a83e02969baf_1221_0.png)

### FIGURE 33-41

![](img/f39ef1cbdb002552be11a83e02969baf_1222_0.png)

### FIGURE 33-42

![](img/f39ef1cbdb002552be11a83e02969baf_1222_1.png)

### FIGURE 33-43

## XAML Views

Adaptive triggers can help support a lot of different window sizes as well as support layouts of the app for running on the Xbox, the HoloLens, and on the desktop with different resolutions. If the user interface for your app should have more differences than can be solved by using the RelativePanel, the best option can be to use different XAML views. An XAML view contains just XAML code and uses the same code-behind as the corresponding page. You can create different XAML views for the same page for every device family.

You can define XAML views for mobile devices by creating a folder DeviceFamily-Mobile. The device-specific folder always starts with the name DeviceFamily. Examples of other device families supported are Team, Desktop, and IoT. You can use this device family name as postfix to specify XAML views for the corresponding device family. You create an XAML view using the XAML View Visual Studio item template. This template creates the XAML code but no code-behind file. This view needs to have the same name as the page where the view should be exploited.

Instead of creating a different folder for the mobile XAML views, you can also create the views in the same folder as the page, but the view file is named using DeviceFamily-Mobile.

## Deferred Loading

For a faster UI, you can delay creation of controls until they are needed. On small devices, some controls might not be needed at all, but with larger screens and faster systems they are needed. With previous versions of XAML applications, elements that have been added to the XAML code also have been instantiated. This is no longer the case with Windows 10. Here you can defer loading of controls as they are needed.

You can use deferred loading with adaptive triggers to load only some controls at a later time. One sample scenario where this is useful is when you have a smaller window that the user can resize to be larger. With the smaller window, some controls should not be visible, but they should be visible with the bigger size of the window. Another scenario where deferred loading can be useful is when some parts of the layout may take more time to load. Instead of letting the user wait until he sees the complete loaded layout, you can use deferred loading.

To use deferred loading, you need to add the x:Load attribute with a value False to a control, as shown in the following code snippet with a Grid control. This control also needs to have a name assigned to it (code file LayoutSamples/Views/DeferLoadingPage.xaml):

```xml
<Grid x:Load="False" x:Name="deferGrid">
    <Grid.ColumnDefinitions>
        <ColumnDefinition />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition />
        <RowDefinition />
    </Grid.RowDefinitions>
    <Rectangle Fill="Red" Grid.Row="0" Grid.Column="0" />
    <Rectangle Fill="Green" Grid.Row="0" Grid.Column="1" />
    <Rectangle Fill="Blue" Grid.Row="1" Grid.Column="0" />
    <Rectangle Fill="Yellow" Grid.Row="1" Grid.Column="1" />
</Grid>
```

To make this deferred control visible, all you need to do is invoke the FindName method to access the identifier of the control. This not only makes the control visible but also loads the XAML tree of the control before the control is made visible (code file LayoutSamples/Views/DeferLoadingPage.xaml.cs):

```csharp
private void OnDeferLoad(object sender, RoutedEventArgs e)
{
    FindName(nameof(deferGrid));
}
```

NOTE The x:Load attribute is new with build 15063. Previous to build 15063, you could use the x:DeferloadingStrategy attribute. x:Load has the advantage that the element can also be unloaded after it was loaded.

When you run the application, you can verify with the Live Visual Tree window that the tree containing the deferGrid element is not available (see Figure 33-44), but after the FindName method is invoked to find the deferGrid element, the deferGrid element is added to the tree (see Figure 33-45).

![](img/f39ef1cbdb002552be11a83e02969baf_1224_0.png)

### FIGURE 33-44

![](img/f39ef1cbdb002552be11a83e02969baf_1224_1.png)

### FIGURE 33-45

NOTE The attribute x:Load has an overhead of about 600 bytes, so you should use it only on elements that need to be hidden. If this attribute is used on a container element, you only pay the overhead once with the element where the attribute is applied to.

## SUMMARY

This chapter introduced many different aspects of programming Windows apps. You’ve seen the foundation on XAML and how it extends XML with attached properties and markup extensions. You’ve seen how to deal with XAML differences in different Windows 10 versions using conditional XAML.

You’ve seen how different screen sizes can be dealt with, options for laying out controls with different panels, and the categories and features of different controls.

The next chapter continues with XAML-based apps, the MVVM pattern, commands, and creating shareable view-models.

## Patterns with XAML Apps

## WHAT'S IN THIS CHAPTER?

- Sharing code
- Creating models
- Creating repositories
- Creating ViewModels
- Navigation between pages
- Adaptive user interfaces
- Using an event aggregator
- List Items with view models

## WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The Wrox.com code downloads for this chapter are found at www.wrox.com on the Download Code tab. The source code is also available at https://github.com/ProfessionalCSharp/ProfessionalCSharp7 in the directories Patterns and PatternsXamarinShared. The libraries are shared between Chapter 34 and Chapter 37, “Xamarin.Forms.”
The code for this chapter contains the project BooksApp.

## WHY MVVM?

Technologies and frameworks change. I created the first version of my company website (http://www.cinnovation.com) with ASP.NET Web Forms. When ASP.NET MVC came along, I tried it out to migrate a feature of my site to MVC. The progress was a lot faster than I expected. Within one day I transformed the complete site to MVC. The site uses SQL Server, integrates RSS feeds, and shows trainings and books. Information about the trainings and books is coming from the SQL Server database. The fast migration to ASP.NET MVC was only possible because I had separation of concerns from the beginning; I had created separate layers for the data access and business logic. With ASP.NET Web Forms it would have been possible to directly use data source and data controls within the ASPX page. Separating the data access and business logic took more time in the beginning, but it
