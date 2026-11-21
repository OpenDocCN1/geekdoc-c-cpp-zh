

## 未来值页面的 XAML

```
<common:LayoutAwarePage
...
<Page.Resources>
<x:String x:Key="AppName">Calculate Future Value</x:String>
<Storyboard x:Name="DropDownResult">
<DoubleAnimationUsingKeyFrames Storyboard.TargetProperty="(UIElement.RenderTransform).(CompositeTransform.TranslateY)"
Storyboard.TargetName="tblFutureValue">
<EasingDoubleKeyFrame KeyTime="0" Value="-59.077"/>
<EasingDoubleKeyFrame KeyTime="0:0:0.8" Value="0"/>
</DoubleAnimationUsingKeyFrames>
</Storyboard>
<DoubleAnimationUsingKeyFrames
Storyboard.TargetProperty="(UIElement.Opacity)"
Storyboard.TargetName="tblFutureValue">
<EasingDoubleKeyFrame KeyTime="0" Value="0.2"/>
<EasingDoubleKeyFrame KeyTime="0:0:0.8" Value="1"/>
</DoubleAnimationUsingKeyFrames>
</Storyboard>
</Page.Resources>
<Grid Style="{StaticResource LayoutRootStyle}" Background="#FF1F3759">
...
<!-- A Grid to hold the user input controls -->
<Grid x:Name="grid" Grid.Row="1" HorizontalAlignment="Left" Height="Auto"
Margin="120,50,0,0" VerticalAlignment="Top" Width="Auto">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto"/>
<ColumnDefinition Width="Auto"/>
</Grid.ColumnDefinitions>
<!-- A stack panel to hold the descriptions -->
<StackPanel x:Name="stackPanel1" HorizontalAlignment="Left"
Height="Auto" Margin="0" VerticalAlignment="Top" Width="198">
<TextBlock x:Name="textBlock" TextWrapping="Wrap"
Text="Monthly Investment" FontSize="22" Margin="0,5,0,0"/>
...</StackPanel>
<!-- A stack panel to accept user input and display the result -->
<StackPanel x:Name="stackPanel2" Grid.Column="1">...>
<TextBox x:Name="txtMonthlyInvestment" TextWrapping="Wrap" Text=""
FontSize="20" Height="36" Tag="Monthly Investment"/>
...
<TextBox x:Name="tblFutureValue" TextWrapping="Wrap" Text=""
Margin="0,20,0,0" FontSize="22" Height="36"
RenderTransformOrigin="0.5,0.5">
<TextBlock.RenderTransform>
<CompositeTransform/>
</TextBlock.RenderTransform>
</TextBox>
<Button x:Name="btnCalculate" Content="Calculate".../>
</StackPanel>
</Grid>
...
```

图 26-7 未来值页面的 XAML（第 1 部分，共 2 部分）

```
<VisualStateManager.VisualStateGroups>
    <!-- Visual states reflect the application's view state -->
    <VisualStateGroup x:Name="ApplicationViewStates">
        ...
        <VisualState x:Name="Snapped">
            <Storyboard>
                ...<!-- Apply different styles to back button and page title -->
                ...
                <!--Apply different styles to other page controls -->
                <ObjectAnimationUsingKeyFrames
                    Storyboard.TargetProperty="(FrameworkElement.Margin)"
                    Storyboard.TargetName="grid">
                    <DiscreteObjectKeyFrame KeyTime="0">
                        <DiscreteObjectKeyFrame.Value>
                            <Thickness>10,61,0,0</Thickness>
                        </DiscreteObjectKeyFrame.Value>
                    </DiscreteObjectKeyFrame>
                </ObjectAnimationUsingKeyFrames>
                <ObjectAnimationUsingKeyFrames
                    Storyboard.TargetProperty="TextBlock.FontSize"
                    Storyboard.TargetName="txtBlock">
                    ...
                </ObjectAnimationUsingKeyFrames>
                <ObjectAnimationUsingKeyFrames
                    Storyboard.TargetProperty="(FrameworkElement.Width)"
                    Storyboard.TargetName="grid">
                    <DiscreteObjectKeyFrame KeyTime="0">
                        <DiscreteObjectKeyFrame.Value>
                            <x:Double>320</x:Double>
                        </DiscreteObjectKeyFrame.Value>
                    </DiscreteObjectKeyFrame>
                </ObjectAnimationUsingKeyFrames>
                <ObjectAnimationUsingKeyFrames
                    Storyboard.TargetProperty="(UIElement.Opacity)"
                    Storyboard.TargetName="txtMonthlyInvestment"/>
                ...
            </Storyboard>
        </VisualState>
    </VisualStateGroup>
</VisualStateManager.VisualStateGroups>
<Page.BottomAppBar>
    <AppBar>
        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition/>
            </Grid.ColumnDefinitions>
            <StackPanel Orientation="Horizontal"
                Grid.Column="0"
                HorizontalAlignment="Right"
                VerticalAlignment="Center">
                <Button x:Name="btnClearAll" IsEnabled="true" Visibility="Visible"
                    Style="{StaticResource DeleteAppBarButtonStyle}"
                    AutomationProperties.Name="Clear All" Click="btnClearAll_Click"/>
            </StackPanel>
        </Grid>
    </AppBar>
</Page.BottomAppBar>
</common:LayoutAwarePage>
```

## 折旧页面的 XAML

```
<common:LayoutAwarePage
    x:Name="pageRoot"
    x:Class="FinancialCalculations.DepreciationPage"
    ...>
    <Page.Resources>
        <x:String x:Key="AppName">Calculate Depreciation</x:String>
        <Storyboard x:Name="ChangeListColor">
            <ColorAnimationUsingKeyFrames Storyboard.TargetProperty=
                "(Control.Foreground).(SolidColorBrush.Color)"
                Storyboard.TargetName="lstDepreciation">
                <EasingColorKeyFrame KeyTime="0" Value="White"/>
                <EasingColorKeyFrame KeyTime="0:0:0.1" Value="Black"/>
            </ColorAnimationUsingKeyFrames>
        </Storyboard>
    </Page.Resources>
    <Grid Style="{StaticResource LayoutRootStyle}" Background="#FF1F3759">
        ...
        <!-- A Grid to hold the user input controls -->
        <Grid x:Name="grid" Grid.Row="1" HorizontalAlignment="Left" Height="Auto"
            Margin="120,50,0,0" VerticalAlignment="Top" Width="Auto">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto"/>
                <ColumnDefinition Width="Auto"/>
            </Grid.ColumnDefinitions>
            <Grid.RowDefinitions>
                <RowDefinition Height="Auto"/>
                <RowDefinition Height="Auto"/>
            </Grid.RowDefinitions>
            ...
            <!-- A stack panel to hold the descriptions -->
            ...
            <!-- A stack panel to accept user input -->
            ...
            <!-- A StackPanel to display results-->
            <StackPanel x:Name="StackPanel1" Grid.Row="1" Grid.ColumnSpan="2"
                HorizontalAlignment="Left" Height="Auto" Margin="0,20,0,0"
                VerticalAlignment="Top" Width="375">
                <TextBlock x:Name="textBlock3" Text="Sum of Years Digits"
                    FontSize="22"/>
                <ListBox x:Name="lstDepreciation" HorizontalAlignment="Left"
                    Height="190" Margin="0,5,0,0" VerticalAlignment="Top" Width="Auto"
                    Foreground="White" Background="White" FontSize="20"/>
                <Button x:Name="btnCalculate" Content="Calculate".../>
            </StackPanel>
        </Grid>
    </Grid>
</common:LayoutAwarePage>
```

## 菜单页面的事件处理程序

图 26-9 展示了菜单页面的两个事件处理程序。当用户单击此页面上的某个按钮时，将执行这些事件处理程序。第一个会显示未来值页面，第二个会显示折旧页面。这里，this 指的是当前页面，就像在 Windows 窗体应用程序中一样。然后，Framework 属性指的是页面的主内容控件，它提供导航功能。最后，使用 Navigate 方法导航到相应的页面。

## 未来值页面的事件处理程序

未来值页面包含一个事件处理程序，当用户单击 Calculate 按钮时执行。该事件处理程序的代码也在图 26-9 中显示。此代码的大部分与您在 Windows 窗体应用程序中使用的代码相同。因此，我将在此只关注主要差异。

首先，if 块中的最后一条语句通过调用 Focus 方法将焦点移至每月投资文本框。这与在 Windows 窗体应用程序中的工作方式相同。唯一的区别是，当您在 Windows 8 应用程序中将焦点移至控件时，必须包含一个参数，指示焦点是使用 Focus 方法显式设置的。

显示错误对话框的代码也有些不同。在这里，您不是调用 MessageBox 类的静态 Show 方法，而是必须创建 MessageDialog 类的实例。该类的构造函数接受两个参数：消息文本和对话框标题。然后，下一条语句通过调用其 ShowAsync 方法显示此对话框。该方法异步启动显示操作，并返回表示该操作的对象。

此事件处理程序中的最后一条语句会启动显示未来值的文本块的动画。在这里，DropDownResult 是页面 XAML 中为动画定义的资源名称。然后，Begin 方法启动此动画。

