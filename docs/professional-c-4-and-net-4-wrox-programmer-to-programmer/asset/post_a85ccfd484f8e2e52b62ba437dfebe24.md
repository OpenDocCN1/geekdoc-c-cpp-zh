
Here you have added a new table row containing a table with a ListView control in one column and a FormView control in the other.

The ListView uses <LayoutTemplate> to output a bulleted list and <ItemTemplate> and <SelectedItemTemplate> to display event details as list items. In <LayoutTemplate>, a container element for items is specified with a PlaceHolder control that has the ID="itemPlaceholder" attribute. To facilitate selection, you raise a Select command from the event name link rendered in <ItemTemplate>, which automatically changes the selection. You also use the OnSelectedIndexChanged event, triggered when the Select command changes the selection, to ensure that the list display updates itself to display the selected item in a different style. The event handler for this is shown in the following code:

```
protected void EventList_SelectedIndexChanged(object sender, EventArgs e)
{
    EventList.DataBind();
}
```

You also need to ensure new events are added to the list:

```
if (queryResult == 1)
{
    resultLabel.Text = "Event Added.";
    EventData = null;
    calendar.SelectedDate =
        GetFreeDate(calendar.SelectedDate.AddDays(1));
    GridView1.DataBind();
}
EventList.DataBind();
```

Now selectable event details are available in the table, as shown in Figure 40-14.

There is much more that you can do with templates and data-bound controls in general, enough in fact to fill a whole book. However, this should be enough to get you started with your experimentation.

![](img/70ec1e507fa16a933b9a183760a019c9_1241_0.png)

## APPLICATION CONFIGURATION

Throughout this chapter, we have alluded to the existence of a conceptual application containing web pages and configuration settings. This is an important concept to grasp, especially when configuring your web site for multiple concurrent users.

A few notes on terminology and application lifetime are necessary here. An application is defined as all files in your project, and is configured by the web.config file. An Application object is created when an application is started for the first time, which will be when the first HTTP request arrives. Also at this time, the Application_Start event is triggered and a pool of HttpApplicationState instances is created. Each incoming request receives one of these instances, which performs request processing. Note that this means HttpApplication objects do not need to cope with concurrent access, unlike the global Application object. When all HttpApplication instances finish their work, the Application_End event fires and the application terminates, destroying the Application object.

The event handlers for the events mentioned earlier (along with handlers for any other events discussed in this chapter) can be defined in a global.asax file, which you can add to any web site project (it is listed as Global Application Class in the templates that you see when you add a new item to a web application). The generated file contains blanks for you to fill in, for example:

```
void Application_Start(Object sender, EventArgs e)
{
    // Code that runs on application startup
}
```

When an individual user accesses the web application, a session is started. Similar to the application, this involves the creation of a user-specific Session object, along with the triggering of a Session_Start event. Within a session, individual requests trigger Application_BeginRequest and Application_EndRequest events. These can occur several times during the scope of a session as different resources within the application are accessed. Individual sessions can be terminated manually, or will time out if no further requests are received. Session termination triggers a Session_End event and the destruction of the Session object.

Against the background of this process, you can do several things to streamline your application. If all instances of your application use a single, resource-heavy object, for example, then you might consider instantiating it at the application level. This can improve performance and reduce memory usage with multiple users because in most requests no such instantiation will be required.

Another technique you can use is to store session-level information for use by individual users across requests. This might include user-specific information that is extracted from a data store when the user first connects (in the Session_Start() event handler), and is made available until the session is terminated (through a timeout or user request).

These techniques are beyond the scope of this book — and you might want to consult Professional ASP.NET 4: in C# and VB (Wiley Publishing, Inc., 2010, ISBN 978-0470-502204) for details — but it helps to have a broad understanding of the processes.

Finally, you need to look at web.config files. A web site will usually have one of these in its root directory (although it is not created for you by default), and may have additional ones in subdirectories to configure directory-specific settings (such as security). The PCSWebSite3 web site developed in this chapter received an auto-generated web.config file when you added a stored database connection string, which you can see in the file:

```
<connectionStrings>
    <add name="MRBConnectionString"
         connectionString="Data Source=.\\SQLEXPRESS;
         AttachDbFilename=|DataDirectory|\\MeetingRoomBooker.mdf;
         Integrated Security=True;User Instance=True"
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

If you ran the project in debug mode, then you will also see some additional settings in the `web.config` file. You can edit `web.config` files manually, but you can also configure web sites (and their underlying configuration files) using a tool that is accessible on the web site menu in Visual Studio, under ASP.NET Configuration. The display for this tool is shown in Figure 40-15. As you can see from the figure, this tool lets you configure a number of settings, including security. You will see much more of this tool in the next chapter.

![](img/70ec1e507fa16a933b9a183760a019c9_1243_0.png)

FIGURE 40-15

## SUMMARY

This chapter has provided an overview of web application creation with ASP.NET. You have seen how you can use C# in combination with web server controls to provide a truly rich development environment. You have developed an event-booking sample application which illustrates many of the techniques available, such as the variety of server controls that exist, and data binding with ADO.NET.

Specifically, you have seen the following:

- An introduction to ASP.NET and how it fits in with .NET development in general
- How the basic syntax of ASP.NET works, how state management is achieved, and how to integrate C# code with ASP.NET pages
- How to create an ASP.NET web application using Visual Studio, and what options exist for hosting and testing web sites
- A summary of the web controls available to ASP.NET developers, and how they work together to deliver dynamic and/or data-driven content
- How to work with event handlers to both detect and act on user interaction with controls and customize controls via page and rendering events
- How to bind data to web controls, and format the data displayed using templates and data-binding expressions
- How to put all this together to build a meeting room booker application

With this information, you are already at a point where you could assemble powerful web applications of your own. However, we’ve only scratched the surface of what’s possible. So, before you put down this book and dive into your own web development, we recommend that you keep reading. In Chapter 41, you expand your knowledge of ASP.NET by looking at some more important web topics, including master pages, skinning, and personalization. And trust us — the results are worth it!

## ASP.NET Features

### WHAT'S IN THIS CHAPTER?

- User and custom controls
- Master pages
- Site navigation
- Security
- Themes
- Web Parts
- ASP.NET AJAX

In this chapter you look at some of the techniques that ASP.NET supplies to enhance your web sites and applications. These techniques make it easier for you to create web sites and applications, make it possible for you to add advanced functionality, and improve the user experience.

Sometimes the built-in web controls, however powerful, don't quite match up with your requirements for a specific project. In the first part of this chapter, you examine the options available to control developers and assemble some simple user controls of your own. You also look at the basics of more advanced control construction.

Next, you look at master pages, a technique that enables you to provide templates for your web sites. Using master pages you can implement complex layouts on web pages throughout a web site with a great deal of code reuse. You also see how you can use the navigation web server controls in combination with a master page to provide consistent navigation across a web site.

Site navigation can be made user-specific, such that only certain users (those that are registered with the site, or site administrators, say) can access certain sections. You also look at site security and how to log in to web sites — something that is made extremely easy via the login web server controls.

After that, you look at some more advanced techniques, namely, providing and choosing themes for web sites, and how to use Web Parts to enable your users to dynamically personalize web pages by positioning and customizing controls on a page.
