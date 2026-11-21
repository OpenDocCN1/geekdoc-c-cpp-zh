
## The architecture of ASP.NET Ajax

![](img/5cb033197cf93d63092d2de16fc45438_830_0.png)

### Components of ASP.NET Ajax

| Component | Description |
| :--- | :--- |
| ASP.NET Ajax client-side framework | A JavaScript library that's loaded on the client to support the ASP.NET Ajax server controls. |
| ASP.NET Ajax server controls | Five server controls that encapsulate other ASP.NET controls on the web page to indicate that they will be controlled on the client by the ASP.NET Ajax client-side framework. |
| ASP.NET Ajax Control Toolkit | An open source project that provides more than 40 ASP.NET controls that you can use to build Ajax-enabled web applications. |

### Description

- An asynchronous postback is the process used by ASP.NET to perform a partial-page update. During an asynchronous postback, the view state of the web page is sent to the server, which processes the request and sends back the new view state of the controls being updated.
- The ASP.NET Ajax server controls enclose other ASP.NET server controls to make them Ajax-enabled. These controls can then be updated using an asynchronous postback.
- A single page can have one or more groups of Ajax-enabled controls that can be updated independently or simultaneously. Server controls that are not Ajax-enabled still trigger a full postback that causes the entire page to be reloaded.
- The ASP.NET Ajax Control Toolkit adds animation and effects to standard server controls. It started as a joint effort between Microsoft and the ASP.NET Ajax community, but is now maintained by DevExpress.

## The ASP.NET Ajax server controls

Figure 23-4 describes the five ASP.NET Ajax server controls that you can use to enable and manage asynchronous postbacks on a web page. These controls allow the other controls on the page to participate in an asynchronous postback. You’ll find these controls in the Ajax Extensions group of the Toolbox in Visual Studio.

The ScriptManager control is the primary control that enables asynchronous postbacks, and it must be on a page for ASP.NET Ajax to work. It is often placed on a master page so all the pages that use the master page are Ajax-enabled. The other Ajax controls can then be placed on either the master page or content pages.

In addition to enabling asynchronous postbacks, the ScriptManager control provides for loading and managing additional JavaScript files. It also provides for registering web services so they can be accessed by JavaScript code on the client. Web services provide a way for one website to communicate with another website. You’ll learn more about web services in the next chapter.

Note that you can have only one ScriptManager control on a page. If, for example, you add a ScriptManager control to a master page, you can’t also add one to a content page that uses the master page. However, you can add a ScriptManagerProxy control to the content page. This control lets you load additional JavaScript files or register additional services needed by the content page but not by all the pages that use the master page.

In this context, a proxy is an object that’s created on the client that you can use to access a service that’s running on the server. When you use the ScriptManagerProxy control, it automatically creates the proxy for you.

After you add a ScriptManager control to a page, you can use the UpdatePanel control to enclose standard ASP.NET server controls. Then, the controls inside the UpdatePanel control are updated by Ajax when an asynchronous postback occurs. Note that you can have multiple UpdatePanel controls on a page. You can also have controls outside the UpdatePanel controls. If an event occurs on one of those controls, a full postback occurs on the web page, unless it has been designated as a trigger for an update panel.

Although an asynchronous postback is faster than a full postback, there may be times when an asynchronous postback takes more than a few seconds to perform. In that case, you may want to provide a visual indication that the postback is in progress. To do that, you can use the UpdateProgress control.

If you want to trigger an asynchronous postback at a set time interval, you can use the Timer control. This can be useful if you want to poll the server for any updates that need to be displayed. Keep in mind, however, that if an asynchronous postback is triggered too often, the load on the server can increase dramatically.

## ASP.NET Ajax server controls

| Control | Description |
|---|---|
| ScriptManager | Enables the use of the other ASP.NET Ajax controls, loads the ASP.NET Ajax client-side framework, and manages client-side JavaScript code. |
| ScriptManagerProxy | Extends the scripting services provided by a ScriptManager control. |
| UpdatePanel | Identifies a set of server controls to be updated using an asynchronous postback. |
| UpdateProgress | Provides visual feedback that an asynchronous postback is in progress. |
| Timer | Periodically triggers an asynchronous postback on an UpdatePanel control. |

### The ScriptManager control

- You can only have one ScriptManager control on a page. This includes master and content pages. If you put a ScriptManager control on a master page, you can’t use one on a content page. If there is more than one ScriptManager control on a page, an Invalid Operation exception is generated.
- The ScriptManager control can also be used to load and manage additional JavaScript files and to register web services so they can be accessed by JavaScript code on the client. See figure 23-6 for details.

### The ScriptManagerProxy control

- The ScriptManagerProxy control lets you load JavaScript files and register web services. It can be used in a content page if the master page contains a ScriptManager control.

### The UpdatePanel control

- The UpdatePanel control is a container control that holds other server controls that will be updated during an asynchronous postback. All controls inside an UpdatePanel control will be updated at the same time. A page can contain multiple UpdatePanel controls, each containing a different set of controls.

### The UpdateProgress control

- The UpdateProgress control provides a visual indication that an asynchronous postback is in progress. Then, the user will know to wait until the postback completes before doing anything else on the page.

### The Timer control

- When one or more UpdatePanel controls need to be updated automatically, you can use the Timer control to trigger partial-page updates at a set time interval.

## The ASP.NET Ajax Control Toolkit

The ASP.NET Ajax Control Toolkit provides more dynamic, visually appealing user interface controls and control extensions. It is not a required component of ASP.NET Ajax and it is not built into Visual Studio. Instead, it’s an open source project hosted at the DevExpress website that you can download and use for free. The URL for this website is shown in figure 23-5.

This figure also lists some of the most common controls and control extensions in the toolkit. The control extensions extend the functions of existing ASP.NET controls. For example, the Calendar extension extends the function of a TextBox control.

The toolkit currently contains over fifty controls and control extensions, and more are being added with every release. To view descriptions of these controls and extensions along with live examples, you can go to the website in this figure.

The toolkit is not an official part of ASP.NET. It is an open source project developed as a joint effort between Microsoft and the community at the Codeplex website and is now maintained by DevExpress. You should check the toolkit website often for new features, bug fixes, and security vulnerabilities.

### The URL for the Ajax Control Toolkit

https://www.devexpress.com/Products/AJAX-Control-Toolkit/

### Common controls and extensions in the ASP.NET Ajax Control Toolkit

| Control/Extension | Description |
|---|---|
| Accordion | Contains multiple panes of content, but only displays one at a time. |
| Animation | Adds methods to change the position, size, opacity, and color of a control. They can be combined to create many dynamic effects. |
| Calendar | Shows a calendar in a pop-up window for easy date entry. |
| CollapsiblePanel | Provides a one-click, hide/show effect for a control. |
| DragPanel | Lets the user move a panel of content around on the page. |
| HoverMenu | Displays a menu when the user hovers over a control. |
| ModalPopup | A pop-up control that hides the page until the user selects an option. |
| NumericUpDown | Adds up and down arrows to a text box for changing the value. |
| PopupControl | Hides a set of controls until they are displayed in a pop-up window. |
| RoundedCorners | Adds rounded corners to a control. |
| Slider | Lets the user enter a value by dragging a slider. |
| SlideShow | Shows multiple images in one image tag. The images can change automatically or the user can manually scroll back and forth. |
| TabContainer/TabPanel | Shows multiple panes of content in a tabbed format. |

### Description

- The ASP.NET Ajax Control Toolkit provides a number of controls and control extensions that can make the user interface for an application look and work better.
- To install the ASP.NET Ajax Control Toolkit, download the installer file from the DevExpress website at the URL shown above. Then, run the installer file and accept the license agreement to add the toolkit to Visual Studio.
- The DevExpress website also includes documentation and live demonstrations of the controls and extensions in the ASP.NET Ajax Control Toolkit.
