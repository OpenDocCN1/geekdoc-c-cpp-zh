# # The aspx code for the Order page

Figure 9-11 presents the aspx code for the Order page of the Shopping Cart application. As you can see, this code includes two Content controls. The first one includes a link element that identifies the external style sheet that will used to format this page. When the Order page is displayed, the styles in this style sheet will be combined with the styles in the external style sheet for the master page, but the styles in the page style sheet will override the same styles in the master style sheet.

The second Content control contains the main content for the page. This is the same content that would normally be included in the form element of a page. Because of that, you shouldn't have any trouble understanding it.

When you create a content page, ASP.NET generates one Content control for each placeholder in the master page. Note here, though, that the third Content control is missing. That's because the default content for the footer has been accepted, which removed the Content control from the form. If the default content had been overridden, the Content control would still be there.

The Order page also leaves the Title attribute in the Page directive empty, which is how it is by default when the content page is created. Because it's empty, the Order page will display the master page's title in the browser.