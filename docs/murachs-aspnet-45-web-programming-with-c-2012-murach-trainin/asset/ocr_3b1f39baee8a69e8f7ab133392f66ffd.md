# The ASP.NET Ajax server controls

Figure 22-4 describes the five ASP.NET Ajax server controls that you can use to enable and manage asynchronous postbacks on a web page. These controls allow the other controls on the page to participate in an asynchronous postback. You'll find these controls in the Ajax Extensions group of the Toolbox in Visual Studio.

The ScriptManager control is the primary control that enables asynchronous postbacks, and it must be on a page for ASP.NET Ajax to work. It is often placed on a master page so all the pages that use that master page are Ajax-enabled. The other Ajax controls can then be placed on either the master page or content pages.

In addition to enabling asynchronous postbacks, the ScriptManager control provides for loading and managing additional JavaScript files. It also provides for registering web services so they can be accessed by JavaScript code on the client. Web services provide a way for one web site to communicate with another web site. You'll learn more about web services in the next chapter.

Note that you can have only one ScriptManager control on a page. If, for example, you add a ScriptManager control to a master page, you can't also add one to a content page that uses the master page. However, you can add a ScriptManagerProxy control to the content page. This control lets you load additional JavaScript files or register additional services needed by the content page but not by all the pages that use the master page.

In this context, a proxy is an object that's created on the client that you can use to access a service that's running on the server. When you use the ScriptManagerProxy control, it automatically creates the proxy for you.

After you add a ScriptManager control to a page, you can use the UpdatePanel control to enclose standard ASP.NET server controls. Then, the controls inside the UpdatePanel control are updated by Ajax when an asynchronous postback occurs. Note that you can have multiple UpdatePanel controls on a page. You can also have controls outside the UpdatePanel controls. If an event occurs on one of those controls, a full postback occurs on the web page, unless it has been designated as a trigger for an update panel.

Although an asynchronous postback is faster than a full postback, there may be times when an asynchronous postback takes more than a few seconds to perform. In that case, you may want to provide a visual indication that the postback is in progress. To do that, you can use the UpdateProgress control.

If you want to trigger an asynchronous postback at a set time interval, you can use the Timer control. This can be useful if you want to poll the server for any updates that need to be displayed. Keep in mind, however, that if an asynchronous postback is triggered too often, the load on the server can increase dramatically.