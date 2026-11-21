
## How to use the ASP.NET Ajax server controls

The ASP.NET Ajax server controls can be added to almost any page to manage asynchronous postbacks. In the topics that follow, you'll learn the details of using each of the five controls.

### How to use the ScriptManager control

As you have learned, you must add a ScriptManager control to a web page to enable asynchronous postbacks. Figure 23-6 presents some common properties of this control along with some code examples. Note that this code must be added inside a Form element before any other ASP.NET Ajax controls.

By default, all the JavaScript code for a page is loaded before the user interface is displayed. This ensures that the user interface is fully functional when it's displayed. In some cases, though, loading the scripts first makes the user interface take too long to display. Then, you should consider setting the LoadScriptsBeforeUI property to False so the user interface is displayed before the JavaScript is loaded. If you do that, keep in mind that the user interface may not be fully functional when it's first displayed.

The AsyncPostBackTimeout property determines how long the ASP.NET Ajax client-side framework waits for a response after triggering an asynchronous postback. If a response isn't received within the specified time period, an exception is raised and the postback is cancelled. If the value of this property is set to a time interval that's too short, users will see a larger number of errors. If it's set to a time interval that's too long, users will wait too long to find out that there's a problem with the request.

The IsInAsyncPostBack property is a read-only Boolean value that is set to True while an asynchronous postback is in progress. This property can be examined by either client-side or server-side code. In most cases, you'll use it in the Load event handler for a web page. Because this event handler is executed for full postbacks as well as asynchronous postbacks, you can use the IsInAsyncPostBack property to execute code depending on which type of postback is being performed. For example, code that initializes a control would not run during an asynchronous postback.

In addition to setting properties of the ScriptManager control, you can add Scripts and Services child elements. You use the Scripts element to load additional JavaScript code. Within this element, you code ScriptReference elements that identify the files that contain the code.

You use the Services element to create service proxies that allow the use of web services in client-side JavaScript code. Within this element, you code ServiceReference elements that specify the location of the svc file for each WCF service or the asmx file for each ASMX web service.

### Common properties of the ScriptManager control

| Property | Description |
| :--- | :--- |
| AsyncPostBackTimeout | Sets the time in seconds before an asynchronous postback times out if there is no response. The default is 90. |
| EnablePageMethods | Determines if static methods on an ASP.NET page that are marked as web methods can be called from client scripts as if they're part of a service. The default is False. |
| EnableScriptLocalization | Determines if the server looks for localized versions of script files and uses them if they exist. The default is True. |
| IsInAsyncPostBack | A read-only Boolean value that is True if the page is currently processing an asynchronous postback. |
| LoadScriptsBeforeUI | Determines if scripts are loaded before or after user interface elements. If False, the user interface may load more quickly but not be functional at first. The default is True. |

### The aspx code for a ScriptManager control

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
</asp:ScriptManager>
```

### The aspx code for a ScriptManager control that registers scripts

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
<Scripts>
<asp:ScriptReference Path="~/Scripts/SampleScript.js" />
<asp:ScriptReference Assembly="SampleAssembly"
Name="SampleAssembly.SampleScript.js" />
</Scripts>
</asp:ScriptManager>
```

### The aspx code for a ScriptManager control that registers two web services

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
<Services>
<asp:ServiceReference
Path="http://www.example.com/Services/SampleService.svc" />
<asp:ServiceReference
Path="~/Services/SampleService.asmx" />
</Services>
</asp:ScriptManager>
```

### Description

- The Scripts element of a ScriptManager control can contain ScriptReference elements that cause the ScriptManager control to load and manage additional scripts. The ScriptReference elements can load JavaScript code from a file using the Path property or from an assembly using the Assembly and Name properties.
- The Services element of a ScriptManager control can contain ServiceReference elements that cause the ScriptManager to create service proxies. To create a WCF service proxy, code a Path property that points to the svc file for the service. To create an ASMX web service proxy, code a Path property that points to the asmx file for the web service.

### How to use the ScriptManagerProxy control

The ScriptManagerProxy control is used to extend the capabilities of a ScriptManager control. The most common scenario for using a ScriptManagerProxy control is when you use a ScriptManager control on a master page and you want to add either JavaScript code or a service proxy to a content page that uses that master page. This is illustrated in figure 23-7, which shows a content page that uses a master page that contains a ScriptManager control.

Unlike the ScriptManager control, you can have more than one ScriptManagerProxy control on a page. However, these controls can’t be used to modify the properties of the ScriptManager control. They can only add additional ScriptReference and ServiceReference elements to a page. As you can see in the second and third examples in this figure, you code these elements just like you do a ScriptManager control.

### A content page with a ScriptManagerProxy control

![](img/5cb033197cf93d63092d2de16fc45438_838_0.png)

### The aspx code for the ScriptManagerProxy control

```xml
<asp:ScriptManagerProxy ID="ScriptManagerProxy1" runat="server">
</asp:ScriptManagerProxy>
```

### The aspx code for a ScriptManagerProxy control that registers scripts

```xml
<asp:ScriptManagerProxy ID="ScriptManager1" runat="server">
    <Scripts>
        <asp:ScriptReference Path="~/Scripts/SampleScript.js" />
        <asp:ScriptReference Assembly="SampleAssembly"
            Name="SampleAssembly.SampleScript.js" />
    </Scripts>
</asp:ScriptManagerProxy>
```

### The aspx code for a ScriptManagerProxy control that registers a service

```xml
<asp:ScriptManagerProxy ID="ScriptManager1" runat="server">
    <Services>
        <asp:ServiceReference
            Path="http://www.example.com/Services/SampleService.svc" />
    </Services>
</asp:ScriptManagerProxy>
```

### Description

- The ScriptManagerProxy control lets you extend the scripting services that are provided by a ScriptManager control. It’s used most often on a content page whose master page contains a ScriptManager control.
- You can have multiple ScriptManagerProxy controls on a page. However, the ScriptManagerProxy controls can’t override the properties of the ScriptManager control.

### How to use the UpdatePanel control

The UpdatePanel control encloses other server controls that are updated during an asynchronous postback. These controls are placed inside the ContentTemplate element of the UpdatePanel control. Then, the controls within this element are updated as a group. Figure 23-8 shows how to use the UpdatePanel control.

When controls are added to an update panel, they are automatically made triggers for the panel. That means that if any of the controls cause an asynchronous postback, the panel is updated. In most cases, that’s what you want. If you don’t want the controls in an update panel to trigger an update, however, you can set the ChildrenAsTriggers property of the panel to False. Then, you’ll need to identify the controls that trigger an update in the Triggers element of the UpdatePanel control. You’ll learn about this element in just a minute.

As you have learned, you can have as many UpdatePanel controls on a page as you need. In addition, UpdatePanel controls can be nested inside each other. If you nest UpdatePanel controls, you should know that server controls in a child update panel won’t trigger the update of the parent panel. That’s true even if the ChildrenAsTriggers property of the panels is set to True.

By default, a panel is updated any time an asynchronous postback occurs on the page. This behavior is controlled by the UpdateMode property of the UpdatePanel control, which is set to Always by default. If you want a panel to be updated only when an asynchronous postback is caused by one of the panel’s triggers, you can set the UpdateMode property to Conditional. Note that if an UpdatePanel control is nested inside another UpdatePanel control, it is always updated when its parent UpdatePanel control is updated. Also note that if you set the ChildrenAsTriggers property to False, you must set the UpdateMode property to Conditional or an exception will occur.

You can specify the controls that cause a panel to be updated in the Triggers element of the control, as illustrated in the second example in this figure. Here, the Triggers element includes two asp elements. The AsyncPostBackTrigger element identifies a control that causes an asynchronous postback to occur. In this case, the control is defined outside the update panel. However, you can also use this element for a control that’s defined within an update panel. If necessary, you can use the EventName property to name the event that causes the postback. If this property is omitted, the postback occurs for the default event of the control.

The second element, PostBackTrigger, names a control inside the update panel that causes a full postback to occur rather than an asynchronous postback. In other words, instead of causing just the panel to be updated, it causes the entire page to be reloaded.

This figure also lists two compatibility issues you may encounter when you use certain controls within an UpdatePanel control. You’ll want to be aware of these issues before you use the UpdatePanel control so you can avoid any potential problems when you use these controls.
