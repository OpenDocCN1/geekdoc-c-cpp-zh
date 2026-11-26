```
<uri:UriMapping Uri="JournalSettings"
MappedUri="/Views/Journal/JournalSettings.xml" />
<uri:UriMapping Uri="Journals/{username}"
MappedUri="/Views/Journal/PublicJournal.xml?user={username}" />
</uri:UriMapper>
```

A quick look at the preceding code should tip you off that you will also need to add a new Page control to the Silverlight project in the Views folder called ResetPassword.

There are a couple of requirements for the user interface of this new page:

+   - When users arrive at this page, they should be expected to enter the e-mail address that they used during registration. A TextBox control is required to hold this value.
+   - Once the user enters this value, he or she clicks a Submit button and a UserInformation object for the supplied e-mail address is retrieved.
+   - Assuming that the e-mail address is valid, the user is then presented with the security question and a TextBox control to hold the security answer.
+   - If the security question is answered correctly, a MessageBox control is displayed letting the user know that a new password has been sent to them.

Listing 12-3 shows the XAML code required for the ResetPassword user interface. Notice how the only items that are visible by default are the e-mail address collection StackPanel and the Submit button. The security question and answer StackPanel are hidden until valid user information has been retrieved.

# LISTING 12-3: ResetPassword.xaml

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.ResetPassword"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:navigation="clr-namespace:System.Windows.Controls.Navigation;assembly=System.Windows.Controls.Navigation"
Title="FitnessTrackerPlus - Reset Password">
<navigation:Page.Resources>
<Style x:Key="BorderStyle" TargetType="Border">
<Setter Property="BorderBrush" Value="#FF000000" />
<Setter Property="BorderThickness" Value="3" />
<Setter Property="Width" Value="600" />
</Style>
<Style x:Key="MainStackPanelStyle" TargetType="StackPanel">
<Setter Property="HorizontalAlignment" Value="Center" />
</Style>
<Style x:Key="EmailStackPanelStyle" TargetType="StackPanel">
<Setter Property="Orientation" Value="Horizontal" />
<Setter Property="Margin" Value="0,10,0,0" />
</Style>
<Style x:Key="MessageStackPanelStyle" TargetType="StackPanel">
<Setter Property="Orientation" Value="Horizontal" />
```