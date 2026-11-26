```
NavigationMenu.NavigationMenuItemSelected += new
NavigationMenu.NavigationMenuEventHandler(NavigationMenu_
NavigationMenuItemSelected);
}

private void NavigationService_FragmentNavigation(object sender,
FragmentNavigationEventArgs e)
{
    // Extract the fragment URI and navigate to the desired page
    // this should be FoodLog, ExerciseLog, MeasurementLog, etc...
    if (!String.IsNullOrEmpty(e.Fragment))
    {
        InnerNavigation.Navigate(new Uri(e.Fragment,
        UriKind.Relative));
    }

private void NavigationMenu_NavigationMenuItemSelected(object sender,
FitnessTrackerPlus.Controls.NavigationMenuEventArgs e)
{
    // If the user clicked logout handle it as a special case
    // log the user out of the site and navigate to the main home page
    if (e.NextAction == "Logout")
    {
        WebContext.Current.Authentication.LoggedOut += (se, ev) =>
        {
            NavigationService.Navigate(new Uri("Home",
            UriKind.Relative));
        };
        WebContext.Current.Authentication.Logout(false);
    }
    else
    NavigationService.Navigate(new Uri(e.NextAction,
    UriKind.Relative));
    }
#endregion
)
)
```

In Listing 4-7, you probably noticed a special case in the NavigationMenuEventArgs handler. The logout URI is fired from the NavigationMenu when the user wishes to log out of the site. There is no real page to load for this, so this special case is handled simply by navigating back to the main site home page. The authentication service will take care of removing the actual authentication token that exists for the session when the WebContext.Current.Logout method is called.