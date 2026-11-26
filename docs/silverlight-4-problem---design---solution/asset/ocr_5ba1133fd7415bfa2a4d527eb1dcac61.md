# User Interface Code Behind

The first item on your agenda for the code behind is to set up an event handler for the SaveChanges button. In the following code, the SaveChanges_Click event handler method is being assigned in the Loaded event for the Page.

![](bbox=[0.093, 0.203, 0.183, 0.273])

```
Loaded += (s, e) =>
{
    SaveChanges.Click += new RoutedEventHandler(SaveChanges_Click);
};
```

Code snippet AccountSettings.xaml.cs located in the FitnessTrackerPlus project

Next on the list is making sure that the account settings for the currently logged-in user are bound to the main StackPanel control that is hosting all the data entry controls. In the following code, this binding is taking place when the page is navigated to by overriding the OnNavigatedTo event.

![](bbox=[0.093, 0.383, 0.183, 0.453])

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    AccountSettingsPanel.DataContext = Globals.CurrentUser;
}
```

Code snippet AccountSettings.xaml.cs located in the FitnessTrackerPlus project

The only other work left to do is implement the SaveChanges_Click method. In the following code, all the data entry field values are collected and assigned to their respective properties in the Globals.CurrentUser object. The validation rules are checked whenever the values of these properties are assigned. If any of these assignments should fail validation, a ValidationException is thrown. If everything checks out, the UpdateUser method of the UserInformationService is called to persist the new account settings to the database.

![](bbox=[0.093, 0.613, 0.183, 0.683])

```
private void SaveChanges_Click(object sender, RoutedEventArgs e)
{
    try
    {
        Globals.CurrentUser.email_address = Email.Text;
        Globals.CurrentUser.security_question = SecurityQuestion.Text;
        if (!String.IsNullOrEmpty(Password.Password))
            Globals.CurrentUser.password = Password.Password;
        if (!String.IsNullOrEmpty(ConfirmPassword.Password))
            Globals.CurrentUser.confirm_password = ConfirmPassword.Password;
        if (!String.IsNullOrEmpty(SecurityAnswer.Password))
            Globals.CurrentUser.security_answer = SecurityAnswer.Password;
        context.UpdateUser(Globals.CurrentUser, (UpdateUserCallback) =>
        {
            Password.Password = "";
        });
```