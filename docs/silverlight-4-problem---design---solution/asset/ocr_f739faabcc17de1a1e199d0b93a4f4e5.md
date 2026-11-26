# LISTING 12-1: Contact.xaml

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Contact"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lns="clr-
    namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    Title="FitnessTrackerPlus - Contact">
    <navigation:Page.Resources>
        <Style x:Key="BorderStyle" TargetType="Border">
            <Setter Property="BorderBrush" Value="#FF000000" />
            <Setter Property="BorderThickness" Value="3" />
            <Setter Property="Width" Value="600" />
        </Style>
        <Style x:Key="MainStackPanelStyle" TargetType="StackPanel">
            <Setter Property="HorizontalAlignment" Value="Center" />
        </Style>
        <Style x:Key="ReasonStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
        </Style>
        <Style x:Key="ReasonStyle" TargetType="ComboBox">
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="MessageStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
            <Setter Property="Margin" Value="0,20,0,0" />
        </Style>
        <Style x:Key="NameTextBoxStyle" TargetType="TextBox">
            <Setter Property="Width" Value="200" />
            <Setter Property="Height" Value="25" />
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="MessageTextBoxStyle" TargetType="TextBox">
            <Setter Property="AcceptsReturn" Value="True" />
            <Setter Property="Width" Value="400" />
            <Setter Property="Height" Value="200" />
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="SubmissionTextStyle" TargetType="TextBlock">
            <Setter Property="Margin" Value="0,20,0,0" />
        </Style>
        <Style x:Key="SubmissionStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
            <Setter Property="HorizontalAlignment" Value="Center" />
            <Setter Property="Margin" Value="0,10,0,0" />
        </Style>
        <Style x:Key="CaptchaTextBoxStyle" TargetType="TextBox">
            <Setter Property="Margin" Value="10,0,0,0" />
            <Setter Property="Width" Value="100" />
            <Setter Property="Height" Value="25" />
            <Setter Property="HorizontalContentAlignment" Value="Center" />
        </Style>
        <Style x:Key="SubmitButtonStyle" TargetType="Button">
            <Setter Property="HorizontalAlignment" Value="Center" />
```