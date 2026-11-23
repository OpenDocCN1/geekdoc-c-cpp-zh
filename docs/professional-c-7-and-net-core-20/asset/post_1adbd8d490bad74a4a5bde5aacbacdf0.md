
Before Windows 10 build 16299, you had to manually construct user interfaces with the SplitView, a hamburger button, and a menu list that shows up within the pane. You can get a sample for this in the code download from the previous edition of the book, Professional C# 6 and .NET Core 1.0, which is necessary to do in case you need to support editions of Windows 10 previous to build 16299. With build 16299, the NavigationView control is available. The NavigationView integrates all this behavior into one control. Figure 33-31 shows the pane of the NavigationView opened. Clicking on the hamburger button or making the app smaller changes the pane to the compact mode as shown in Figure 33-32. Reducing the size of the app even more reduces the left part of the NavigationView to a hamburger button, as shown with Figure 33-33.

![](img/f39ef1cbdb002552be11a83e02969baf_1210_0.png)

FIGURE 33-31

Let's get into the features of the NavigationView. Figure 33-34 highlights the different parts of the NavigationView. The first part defined in the NavigationView is the list of MenuItems. This list contains NavigationViewItem objects. Each of these items contains an Icon, Content, and a Tag. The Tag can be used programmatically to use this information for navigation. With some of these items, a predefined icon is used. The NavigationViewItem tagged with home makes use of a FontIcon with the Unicode number E10F. To separate menu items, you can use the NavigationViewSeparator. With the NavigationViewItemHeader, you can specify a header content for a group of items. Pay attention not to cut this content when the pane is in compact mode. With the code snippet, the NavigationViewItemHeader is hidden if the pane is not fully opened (code file NavigationViewSample/MainPage.xaml):

```xml
<NavigationView x:Name="NavigationView"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <NavigationView.MenuItems>
        <NavigationViewItem Content="Home" Tag="home">
            <FontIcon Glyph="&#xE80F;" />
        </NavigationViewItem>
    </NavigationView.MenuItems>
    <NavigationView.PaneHeader>
        <AutoSuggestBox Content="Main Tools"
            Visibility="{x:Bind NavigationView.IsPaneOpen, Mode=OneWay}"/>
        <NavigationViewItem Icon="AllApps" Content="Apps" Tag="apps"/>
        <NavigationViewItem Icon="Video" Content="Games" Tag="games"/>
        <NavigationViewItem Icon="Audio" Content="Music" Tag="music"/>
    </NavigationView.PaneHeader>
    <!-- ... -->
</NavigationView>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1211_0.png)

FIGURE 33-32

The AutoSuggestBox property of the NavigationView allows adding an AutoSuggestBox control to the navigation. This is shown on top of the menu items. The AutoSuggestBox is covered in Chapter 36 (code file NavigationViewSample/MainPage.xaml):

```xml
<NavigationView.AutoSuggestBox>
    <AutoSuggestBox x:Name="AutoSuggest" QueryIcon="Find"/>
</NavigationView.AutoSuggestBox>
```

With the HeaderTemplate, the top of the app can be customized. The code snippet defines a header template with a Grid, a TextBlock, and a CommandBar (code file NavigationViewSample/MainPage.xaml):

```xml
<NavigationView.HeaderTemplate>
    <DataTemplate>
        <Grid Margin="8, 0, 0">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto"/>
                <ColumnDefinition Width="*"/>
            </Grid.ColumnDefinitions>
            <Grid.RowDefinitions>
                <TextBlock Style="{StaticResource TitleTextBlockStyle}"
                           FontSize="28"
                           VerticalAlignment="Center"
                           Text="{Binding}"
                           Grid.Column="0"/>
                <CommandBar
                    DefaultLabelPosition="Right"
                    Background="{ThemeResource SystemControlBackgroundAltHighBrush}">
                    <AppBarButton Label="Refresh" Icon="Refresh"/>
                    <AppBarButton Label="Import" Icon="Import"/>
                </CommandBar>
            </Grid>
        </DataTemplate>
    </NavigationView.HeaderTemplate>
```

The PaneFooter defines the lower part in the pane. Below the footer, by default a menu item for the Settings is shown; this menu, which is used by many apps, is included by default (code file NavigationViewSample/MainPage.xaml):

```xml
<NavigationView.PaneFooter>
    <HyperlinkButton x:Name="MoreInfoBtn"
        Content="More info"
        Margin="12, 0"/>
</NavigationView.PaneFooter>
```

Finally, the content of the NavigationPane is covered by a Frame control. This control is used to navigate to pages. The NavigationPane surrounds the page content (code file NavigationViewSample/MainPage.xaml):

```xml
<Frame x:Name="ContentFrame" Margin="24">
    <Frame.ContentTransitions>
        <TransitionCollection>
            <NavigationThemeTransition/>
        </TransitionCollection>
    </Frame.ContentTransitions>
</Frame>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1213_0.png)

FIGURE 33-34

## LAYOUT PANELS

The NavigationView control discussed in the previous section is an important control to organize the layout of the user interface. With many new Windows 10 apps you can see this control used for the main layout. There are several other controls to define a layout. This section demonstrates the VariableSizedWrapGrid for arranging multiple items in a grid that automatically wraps, the RelativePanel for arranging items relative to each other or relative to a parent, and adaptive triggers for rearranging the layout depending on the window size.

### StackPanel

If you need to add multiple elements to a control that supports only one control, the easiest way is to use a StackPanel. The StackPanel is a simple panel that shows one element after the other. The orientation of the StackPanel can be horizontal or vertical.

In the following code snippet, the page contains a StackPanel with various controls organized vertically. In the ListBox within the first ListBoxItem contains a StackPanel organized horizontally (code file LayoutSamples/View/StackPanelPage.xaml):

```xml
<Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <StackPanel Orientation="Vertical">
        <TextBox Text="TextBox" />
        <CheckBox Content="Checkbox" />
        <CheckBox Content="Checkbox" />
        <ListBox>
            <ListBoxItem>
                <StackPanel Orientation="Horizontal">
                    <TextBlock Text="One A" />
                    <TextBlock Text="One B" />
                </StackPanel>
            </ListBoxItem>
            <ListBoxItem Content="Two" />
            <Button Content="Button" />
        </ListBox>
    </StackPanel>
</Grid>
```

Figure 33-35 shows the child controls of the StackPanel organized vertically.

![](img/f39ef1cbdb002552be11a83e02969baf_1214_0.png)

FIGURE 33-35

### Canvas

Canvas is a panel that enables you to explicitly position controls. Canvas defines the attached properties Left, Right, Top, Bottom that can be used by the children for positioning within the panel (code file LayoutSamples/Views/CanvasPage.xaml):

Figure 33-36 shows the output of the Canvas panel with the positioned children TextBlock, TextBox, and Button.

```xml
<Canvas Background="LightBlue">
    <TextBlock Canvas.Top="30" Canvas.Left="20">Enter here:</TextBlock>
    <TextBox Canvas.Top="70" Canvas.Left="120" Width="100" />
    <Button Canvas.Top="70" Canvas.Left="230" Content="Click Me!" Padding="4" />
</Canvas>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1215_0.png)

FIGURE 33-36

> NOTE The Canvas control is best used for the layout of graphic elements, like Shape controls shown in Chapter 35.

### Grid

The Grid is an important panel. Using the Grid, you can arrange your controls with rows and columns. For every column, you can specify a column definition. For every row, you can specify a row definition. The following example code lists two columns and three rows. With each column or row, you can specify the width or height. ColumnDefinition has a width dependency property. RowDefinition has a Height dependency property. You can define the width and height in device-independent pixels, or you can set it to Auto to base the size on the content. The Grid also supports sharing rows and columns for the rows and columns have size according to the available space and relative to other rows and columns. When providing the available space for a column, you can set the width property to *. To have the size doubled for another column, you specify 2*. The sample code, which defines two columns and three rows, uses star sizing for the columns (this is the default), the first row has a fixed size, and the second and third row use star sizing again. With this height calculation, the available height is reduced by the 200 pixels from the first row. The remaining area is divided between rows 2 and 3 in the relation 1.5:1.
