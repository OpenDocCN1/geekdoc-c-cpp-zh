Accessing the current profile for the user can be done easily enough by using the WebContext.Current.User object. The WCF RIA Services AuthenticationService you created earlier automatically works with the ASP.NET Profile service behind the scenes to ensure that all the new Profile properties are available from this User object.

The only other item left is adding a handler for the SaveChanges button that will use the AuthenticationService to persist any changes to the public journal settings. In the following code snippet, notice how you make use of the SaveUser method of the AuthenticationService once again to persist changes to the user's Profile data. Once complete, you just display a short MessageBox so that the user knows everything was saved correctly.

![](bbox=[0.08, 0.28, 0.15, 0.35])

```
```csharp
private void SaveChanges_Click(object sender, RoutedEventArgs e)
{
    WebContext.Current.User.AboutText = AboutText.Text;
    WebContext.Current.User.ShareJournal = ShareJournal.IsChecked.Value;
    WebContext.Current.User.ShareFoods = ShareFoods.IsChecked.Value;
    WebContext.Current.User.ShareExercises = ShareExercises.IsChecked.Value;
    WebContext.Current.User.ShareMeasurements = ShareMeasurements.IsChecked.Value;
    WebContext.Current.User.ShareImages = ShareImages.IsChecked.Value;
    WebContext.Current.User.EnableComments = EnableComments.IsChecked.Value;

    WebContext.Current.Authentication.SaveUser((SettingsSaved) =>
    {
        if (!SettingsSaved.HasError)
            MessageBox.Show("Your public journal settings have been successfully updated");
    }, null);
}
```
```

That takes care of the public journal settings page. Now users can log in and set up the sharing of the public journal however they would like. They can share some data, all of their data, or nothing at all. Now comes the difficult part—creating the actual public journal page. There is no sugar-coating the amount of work involved in creating the public journal page. It’s going to take some serious effort, so brew a fresh pot of coffee—you are going to need it!

# # Public Journal

With the public journal settings page complete you can turn your attention toward creating the actual public journal page. As the “Design” section stated, this page will provide an area for some basic “About Me” text along with any food, exercise, and measurement log entries being shared. In addition to displaying shared fitness journal information, this page also needs to provide visitors the option of leaving HTML-based comments. Although it requires more work than if you just provided basic text comments, Silverlight does give you several classes to make interacting with the DOM relatively painless and, as you will see, the HTML Editor in the Ajax Control Toolkit does the bulk of the heavy lifting anyway.