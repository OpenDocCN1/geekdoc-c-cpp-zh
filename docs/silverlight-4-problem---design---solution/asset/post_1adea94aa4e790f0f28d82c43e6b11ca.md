
![](img/48bd489c833bd759ce4dd6ba5f9656fe_171_0.png)

## FIGURE 4-4

![](img/48bd489c833bd759ce4dd6ba5f9656fe_171_1.png)

## FIGURE 4-5

In order to make use of this feature, you have to first modify the Home.xaml page from the previous sample so that the Tag properties of the HyperlinkButton controls are set to #NestedContent and #NestedAdditionalContent. Prefixing the Tag values with the # character will tell the framework that the URI being created is to be a fragment of the current page being viewed. Next, modify the HyperlinkButton_Click event handler, as shown here:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_172_0.png)

```
private void HyperlinkButton_Click(object sender, RoutedEventArgs e)
{
    string tag = (sender as HyperlinkButton).Tag.ToString();
    NavigationService.Navigate(new Uri(String.Format("/Views/Home.xaml{0}",
    tag), UriKind.Relative));
}
```

Code snippet Home.xaml.cs located in the FragmentNavigation project

Note that you are still creating a new URI using the Tag property, but now it is being appended to the URI for Home.xaml. Basically, this will tell the navigation framework to navigate to the current page with the specified fragment in the URI. Your work isn't done yet, however, because now you need to hook up to the FragmentNavigation event so that you can manually force the nested navigation Frame to navigate to the page that was included in the fragment. Here is the event handler for the FragmentNavigation event.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_172_1.png)

```
private void NavigationService_FragmentNavigation(object sender,
    FragmentNavigationEventArgs e)
{
    if (e.Fragment == "*NestedContent*")
        InnerNavigation.Navigate(new Uri("/Views/NestedContent.xaml",
        UriKind.Relative));
    else if (e.Fragment == "*NestedAdditionalContent*")
        InnerNavigation.Navigate(new Uri("/Views/NestedAdditionalContent.xaml",
        UriKind.Relative));
    else
        InnerNavigation.Content = null;
}
```

Code snippet Home.xaml.cs located in the FragmentNavigation project

Although the # character is required when forming the URI, the $ character is the one that is actually displayed in the URL. At this point, you can navigate between the pages and you will have full browser history support as well as Back and Forward button functionality. Only the title is wrong. Even though you are using the fragment feature and the nested pages have their Title property set, the browser will still only use the main navigation frame page title in its display. You can change it but it requires hooking up to the Navigating event of the NavigationService. When listening to this event, you can find out what fragment is being navigated to and update the title of the page this way.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_172_2.png)

```
private void NavigationService_Navigating(object sender,
    NavigatingCancelEventArgs e)
{
    if (e.Uri.OriginalString.EndsWith("*NestedContent*"))
        this.Title = "Nested Content";
    else if (e.Uri.OriginalString.EndsWith("*NestedAdditionalContent*"))
        this.Title = "Nested Additional Content";
    else
        this.Title = "Home Page";
}
```

Code snippet Home.xaml.cs located in the FragmentNavigation project

Although this quick sample listens for the Navigate event from the home page, you could just as easily listen for it in each nested page and update the title instead. Figures 4-6 and 4-7 show the new nested pages with the updated URLs and page titles.

So after looking at all of the options provided with the navigation framework, it seems you can achieve the desired user interface after all. This will let you keep the banner, footer, and navigation area visible at all times without duplicating any of the XAML for those areas into any of the other site pages.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_173_0.png)

## FIGURE 4-6

![](img/48bd489c833bd759ce4dd6ba5f9656fe_174_0.png)

## FIGURE 4-7

## Database, Data Access

This page should be able to utilize the users table and UserInformation LINQ to SQL classes generated in the previous chapter. There should be no other database tables required or LINQ to SQL classes.

## Business Logic

The business logic for this page will need to consist of routines that grab the current UserInformation object to the logged-in user and store it in some kind of global area. This is necessary for two reasons—the first is to provide a way to grab the UserName so you can display a welcome message on this screen, and the second is so that other pages won't have to retrieve the UserInformation class over and over again. In ASP.NET, you always have the option of storing information needed by multiple pages in the Session object for the current user. Because everything you are doing is running only on the client, you won't have this collection available to you. By creating some kind of static, globally available class, you have a place to store variables needed by other areas of the site. The UserInformation object for the logged-in user contains the e-mail address, username, and unique database ID for that user, which will no doubt be required throughout the site; therefore, you should plan on retrieving it from the user home page but storing it globally for further use.

## User Interface Code Behind

There are a few things that the user home page code behind will need to take care of. These are:

- To retrieve the UserInformation object for the logged-in user.
- To display a welcome message and current date when the page is first loaded.
- To handle any navigation events fired from the navigation menu control residing on the page. When an event is fired from that control it should contain the page fragment that the nested navigation Frame will need to navigate to. It will be up to the user home page to make sure that the event handler is implemented and the nested Frame control content is updated when the event is fired.
- To provide users with the ability to switch the currently active site theme. There will be a list of themes available in the banner area and clicking on one of those themes should result in an immediate update of the user interface and all of its controls to reflect that theme. In addition to the theme being changed, you will need to update the user profile to reflect the choice so that it can be restored on the next login. The current user's profile properties should all be available from the AuthenticationService created in the previous chapter so updating this value should not be terribly difficult. In fact, the AuthenticationService will just delegate the actual profile update request to the custom profile provider class you created in the previous chapter.

## Navigation Menu

The navigation menu control will need to provide the user with a list of links to the various pages of the site. This will include links to the food, exercise and measurement logs, public journal, user home, and, of course, logout. If any of these links are clicked, the menu will need to fire an event to the parent to notify it of which link was clicked.

## User Interface

The preference for this menu control would be to present a vertical list of page links with an icon on the side of each link representing in some way the page that will be navigated to. For example, the food log link should have an icon representing food followed by the text-based link to the food log page. A control from the Silverlight Toolkit that should fit very well with the user interface for the menu is the new Accordion control. This control presents a dynamically expanding list of items to the user and you should be able to override the Content property of each AccordionItem to create the list of page links required for the control.

## Database, Data Access, Business Logic

This control will not need to utilize any of the database tables or LINQ to SQL classes. In fact, there really won't be any need to access any of the business logic services at all because its primary focus is just firing an event to let the parent know which page link was clicked.

## User Interface Code Behind

Because you will be using the new Accordion control to implement the menu, the code behind page will need to listen for the SelectionChanged event. Once this event is trapped, you will need to create a new custom event to fire to the parent that will include the page fragment to navigate to. Instead of using a complex switch statement on all possible page links, you should just populate the Tag property of each AccordionItem to reflect the page fragment that you need to include in the event. This will keep the code for the navigation menu relatively simple, and it will be easy to add or remove menu items in the future without having to worry about modifying an existing switch statement or if else snippet.

## Site Announcements

The Site Announcements control will be created to present a list of hyperlinks that the user can click to display any site announcements in a modal child window. The control doesn't need to be overly complicated because you are only trying to relay certain important information about the site to the user. A modal child window will present this information to the user without cluttering up the user interface for the home page. The Site Announcements control should also be visible as soon as the user logs in to the site so it will need to be part of the default view being displayed on the home page.

## User Interface

The user interface for this control will be very simple—just a list of hyperlinks that show the announcement headline from the database. If a user clicks on any of the hyperlinks, then the full announcement text will be displayed in a modal child window.

## Database, Data Access

The database design for this control consists of one table called announcements. The columns required for this table are shown in Table 4-1.

| COLUMN NAME | TYPE | DESCRIPTION |
| :--- | :--- | :--- |
| id | int | Unique identity field for announcements |
| title | varchar(500) | Headline of site announcement |
| content | varchar(max) | Full text of announcement |
| created_date | datetime | Date announcement was added to database |
