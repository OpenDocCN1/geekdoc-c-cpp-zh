
```xml
<Setter Property="NavigateUri" Value="ResetPassword" />
/>
</Style>
</UserControl.Resources>
<Border Style="{StaticResource LoginBorderStyle}">
<Grid Style="{StaticResource LoginBoxGridStyle}">
<Grid.ColumnDefinitions>
<ColumnDefinition />
<ColumnDefinition />
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition />
<RowDefinition />
<RowDefinition />
<RowDefinition />
<RowDefinition />
</Grid.RowDefinitions>
<TextBlock Text="Email Address:" Grid.Row="0" Grid.Column="0"
Style="{StaticResource TextBoxNameStyle}" />
<TextBlock x:Name="EmailAddress" Grid.Row="0" Grid.Column="1"
Style="{StaticResource LoginTextBoxStyle}" />
<TextBlock Text="Password:" Grid.Row="1" Grid.Column="0"
Style="{StaticResource TextBoxNameStyle}" />
<PasswordBox x:Name="Password" Grid.Row="1" Grid.Column="1"
Style="{StaticResource LoginPasswordBoxStyle}" />
<HyperlinkButton Style="{StaticResource ResetPasswordStyle}"
Grid.Column="0" Grid.Row="2" />
<Button x:Name="LoginUser" Style="{StaticResource LoginButtonStyle}"
Grid.Column="1" Grid.Row="2" />
<TextBlock x:Name="LoginError" Style="{StaticResource LoginErrorStyle}"
Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="3" />
</Grid>
</Border>
</UserControl>
```

After the Login control has been modified, you also need to update the UriMapper declaration in the App.xaml file so that the navigation will work correctly. The following code shows the updated UriMapper section:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_496_0.png)

```xml
<uri:UriMapper x:Key="UriMapper">
<uri:UriMapping Uri="Home" MappedUri="/Views/Home.xaml" />
<uri:UriMapping Uri="About" MappedUri="/Views/About.xaml" />
<uri:UriMapping Uri="Contact" MappedUri="/Views/Contact.xaml" />
<uri:UriMapping Uri="Privacy" MappedUri="/Views/Privacy.xaml" />
<uri:UriMapping Uri="Signup" MappedUri="/Views/Signup.xaml" />
<uri:UriMapping Uri="Terms" MappedUri="/Views/Terms.xaml" />
<uri:UriMapping Uri="ResetPassword" MappedUri="/Views/ResetPassword.xaml" />
<uri:UriMapping Uri="UserHome" MappedUri="/Views/UserHome.xaml" />
<uri:UriMapping Uri="Dashboard" MappedUri="/Views/Dashboard.xaml" />
<uri:UriMapping Uri="AccountSettings" MappedUri="/Views/AccountSettings.xaml" />
<uri:UriMapping Uri="FoodLog" MappedUri="/Views/Food/FoodLog.xaml" />
<uri:UriMapping Uri="ExerciseLog" MappedUri="/Views/Exercise/ExerciseLog.xaml" />
<uri:UriMapping Uri="MeasurementLog"
MappedUri="/Views/Measurement/MeasurementLog.xaml" />
<uri:UriMapping Uri="JournalSettings"
MappedUri="/Views/Journal/JournalSettings.xml" />
<uri:UriMapping Uri="Journals/{username}"
MappedUri="/Views/Journal/PublicJournal.xml?user={username}" />
</uri:UriMapper>
```

A quick look at the preceding code should tip you off that you will also need to add a new Page control to the Silverlight project in the Views folder called ResetPassword.

There are a couple of requirements for the user interface of this new page:

- When users arrive at this page, they should be expected to enter the e-mail address that they used during registration. A TextBox control is required to hold this value.
- Once the user enters this value, he or she clicks a Submit button and a UserInformation object for the supplied e-mail address is retrieved.
- Assuming that the e-mail address is valid, the user is then presented with the security question and a TextBox control to hold the security answer.
- If the security question is answered correctly, a MessageBox control is displayed letting the user know that a new password has been sent to them.

Listing 12-3 shows the XAML code required for the ResetPassword user interface. Notice how the only items that are visible by default are the e-mail address collection StackPanel and the Submit button. The security question and answer StackPanel are hidden until valid user information has been retrieved.

### LISTING 12-3: ResetPassword.xaml

```xml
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
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0,10,0,0" />
</Style>
<Style x:Key="SecurityStackPanelStyle" TargetType="StackPanel">
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0,10,0,0" />
<Setter Property="Visibility" Value="Collapsed" />
</Style>
<Style x:Key="SecurityAnswerStackPanelStyle"
TargetType="StackPanel">
<Setter Property="Orientation" Value="Horizontal" />
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0,10,0,0" />
</Style>
<Style x:Key="TextBoxStyle" TargetType="TextBox">
<Setter Property="Margin" Value="10,0,0,0" />
<Setter Property="Width" Value="200" />
<Setter Property="Height" Value="25" />
</Style>
<Style x:Key="SubmitButtonStyle" TargetType="Button">
<Setter Property="HorizontalAlignment" Value="Center" />
<Setter Property="Margin" Value="0,10,0,20" />
<Setter Property="Content" Value="Submit" />
</Style>
</navigation:Page.Resources>
<Border Style="{StaticResource BorderStyle}">
<StackPanel Style="{StaticResource MainStackPanelStyle}">
<StackPanel Style="{StaticResource EmailStackPanelStyle}">
<TextBlock Text="Please enter the email address you used when you registered:" />
<TextBox x:Name="Email" Style="{StaticResource TextBoxStyle}" />
</StackPanel>
<StackPanel x:Name="SecurityPanel" Style="{StaticResource SecurityStackPanelStyle}">
<TextBlock Text="please answer your security question:" />
<TextBlock x:Name="SecurityQuestion" />
<TextBox x:Name="SecurityAnswer" Style="{StaticResource TextBoxStyle}" />
</StackPanel>
<Button x:Name="Submit" Style="{StaticResource SubmitButtonStyle}" />
</Border>
</navigation:Page>
```

Before getting into the code behind for the page, you first need to make a modification to the custom MembershipProvider class. The MembershipProvider class includes an abstract method called ResetPassword that you will need to override. In the following code, the implementation of the ResetPassword method first retrieves the UserInformation object for the user associated with the supplied e-mail address. Next, the user supplied security answer is compared with the one stored in the database. If the two answers match, a random password is generated and encrypted using the SHA1 one-way hash algorithm. Otherwise, the method simply returns null indicating that the user failed to answer the security question correctly. After storing the new password in the database, the unencrypted version of the temporary password is then returned to the caller so that it can be sent to the user.

```csharp
public override string ResetPassword(string username, string answer)
{
    try
    {
        // Ensure that the security answer is correct
        UserInformation currentUser = context.UserInformations.Where(e =>
            e.email_address == username &&
            e.security_answer ==
            FormsAuthentication.HashPasswordForStoringInConfigFile(answer,
            "SHA1")).SingleOrDefault();

        string tempPassword = CreateRandomPassword();

        if (currentUser != null)
        {
            currentUser.password =
            FormsAuthentication.HashPasswordForStoringInConfigFile(tempPassword,
            "SHA1");

            context.SubmitChanges();
            return tempPassword;
        }
    }
    catch (Exception)
    {
    }

    return null;
}

public string CreateRandomPassword()
{
    StringBuilder builder = new StringBuilder();
    Random random = new Random();
    char ch;
    for (int i = 0; i < 5; i++)
    {
        ch = Convert.ToChar(Convert.ToInt32(Math.Floor(26 *
        random.NextDouble() + 65)));
        builder.Append(ch);
        builder.Append(random.Next().ToString()[0]);
    }
    return builder.ToString();
}
```
