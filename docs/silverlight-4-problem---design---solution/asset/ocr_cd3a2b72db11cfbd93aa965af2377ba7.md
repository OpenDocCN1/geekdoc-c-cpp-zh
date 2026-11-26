clicked, this makes for a great place to modify the value of the `<input>` tag. The following code shows the updated version of the `ValidateForm` method modified to inject a comma-delimited string of user registration values into the `custom_paypal_field` tag.

```
[ScriptMember]
public bool ValidateForm()
{
    if (UserRegistration.ValidateItem())
    {
        HtmlElement custom_input =
        HtmlPage.Document.GetElementById("custom_paypal_field");
        custom_input.SetProperty("value", String.Format("{0}, {1}, {2}, {3}",
        newUser.email_address, newUser.password, newUser.security_question,
        newUser.security_answer));
        return true;
    }
    else
    {
        MessageBox.Show("Please ensure that you have filled
out all of the required fields correctly.",
        "FitnessTrackerPlus Signup", MessageBoxButton.OK);
        return false;
    }
}
```

Code snippet Signup.xaml.cs located in the FitnessTrackerPlus_Paypal project

After making this change, all the user registration variables are now accessible from the query string when the user is redirected to the SignupComplete page. Speaking of which — now would be a good time to create this page. You can go ahead and add a new Page to the Views folder called SignupComplete. As discussed previously, the only requirement for this page is that you let the user know that the payment has been completed and details of the payment will be e-mailed to his or her account. Unfortunately, because of this requirement you will not be able to just automatically log the user in and take her to the dashboard page as you had been doing. The user needs to be able to read the required information before moving on. What you can do, however, is present users with a login button that takes them to the dashboard. You won’t need for them to enter their e-mail address and password information again because that information can be easily extracted from the query string. Listing 11-2 shows the XAML code for the SignupComplete page.

# LISTING 11-2: SignupComplete.xaml

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.SignupComplete"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
```