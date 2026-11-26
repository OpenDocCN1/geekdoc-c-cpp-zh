```
NavigationMenuEventArgs e);
public event NavigationMenuEventHandler NavigationMenuItemSelected;
private void FireNavigationEvent(string nextAction)
{
    if (!String.IsNullOrEmpty(nextAction))
    {
        NavigationMenuEventArgs.Selected(this,
            new NavigationMenuEventArgs(nextAction));
    }
}
private void NavigationMenu_SelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    string nextAction = (Menultems.SelectedItem as AccordionItem).Tag.ToString();
    if (NavigationMenuItemSelected != null)
        FireNavigationEvent(nextAction);
}
```

Code snippet NavigationMenu.xaml.cs located in the FitnessTrackerPlus project

Handling the sub-menu item Click event handler is very similar to the main Accordion control's handler. In the following code, the value of the Tag property is extracted and passed to the FireNavigationEvent method resulting in essentially the same behavior as the Accordion SelectionChanged event handler.

![](bbox=[0.09, 0.53, 0.16, 0.6])

```
private void NavigationLink_Click(object sender, RoutedEventArgs e)
{
    string nextAction = (sender as HyperlinkButton).Tag.ToString();
    FireNavigationEvent(nextAction);
}
```

Code snippet NavigationMenu.xaml.cs located in the FitnessTrackerPlus project

It would be nice if this could all be done in one method, but since the Accordion SelectionChanged event handler requires a method signature with a SelectionChangedEventArgs parameter, and the HyperlinkButton uses a standard RoutedEventArgs parameter you will need to maintain both handlers.

# User Home Page

The home page, as discussed during the design stage, has a couple of primary responsibilities such as providing navigation to the rest of the areas of the site, providing the ability to switch themes, and taking care of welcoming the user to the site. This page is the first page users see after logging in and needs to have a very simple easy to follow interface. Just a navigation menu on the left, welcome message, some themes to select from, and a placeholder for the Dashboard control and any other pages that will need to be displayed.