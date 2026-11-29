
The ASP.NET Ajax Extensions contains a set of server-side controls that contain not only server code, but also script code that runs on the client. However, you probably do not even notice that, because the scripts are “automatically” managed by the run-time and the controls — you use these controls just like any other web control in the designer and code behind.

The flagship is the ScriptManager control that is responsible for managing script resources for client components, partial page rendering, localization, web services, and can even manage your custom scripts. You must drop the ScriptManager control onto the page in order to use Ajax features on the page.

The most notable control in the set is the UpdatePanel that enables you to refresh selected parts of the page. You can take almost any existing ASP.NET control, embed it into an UpdatePanel, and it will work asynchronously. As a server-side developer, you do not have to worry about client side scripts; it will just work for most scenarios.

If you want to notify the user that an asynchronous request is currently running in the background, you can use the UpdateProgress control. The UpdateProgress contains a placeholder that you can fill with a static message or a progress image, and it will be automatically displayed when the associated UpdatePanel control executes a request in the background.

Sometimes you want to send the whole page or content of an UpdatePanel to the server at defined intervals. You can use the Timer control that triggers an event on the client that you can process on the server.

To see a simple scenario with these controls, create an ASPX page with a GridView and a SqlDataSource control that retrieves records from the Customer table of the Northwind database. Enable the sorting and paging for the GridView and set the PageSize to 30 to display so many items on the page that the user must scroll down to access the pager and go to the next page.

![](img/82380937858cf194794c233587bd3c1e_883_0.png)

```xml
<asp:GridView runat="server"
    DataSourceID="NorthwindDS"
    AllowPaging="True" PageSize="30"
    AllowSorting="True" />
<asp:SqlDataSource ID="NorthwindDS" runat="server"
    ConnectionString="<%$ ConnectionStrings:Northwind %>"
    SelectCommand="SELECT [CompanyName], [ContactName] FROM [Customers]" />
```

Code file [2-ServerControls/Default.aspx] available for download at Wrox.com

If you compile and try this in a browser, you find that it works as expected — the records are displayed on pages and you can scroll them. However, every time you click on a column header or a page number, the whole page is refreshed. You will notice the quick flicker and that you lose your scroll context.

Let's use the UpdatePanel to Ajax-enable this page!

Your first step should always be to drag the ScriptManager from the Ajax Extensions group of the Toolbox, and drop it onto the top of the page. Without the ScriptManager, the magic will not happen, so do not forget it! Next, drag the UpdatePanel from the same group of the Toolbox and drop it onto the page. Then, select the GridView and the SqlDataSource control, and move it into the grey content placeholder of the UpdatePanel. If you prefer to do it in markup, here is the code that the designer generates:

```xml
<asp:ScriptManager runat="server" />
<asp:UpdatePanel runat="server" id="up">
    <ContentTemplate>
        <asp:GridView runat="server"
            DataSourceID="NorthwindDS"
            AllowPaging="True" PageSize="30"
            AllowSorting="True" />
        <asp:SqlDataSource ID="NorthwindDS" runat="server"
            ConnectionString="<%$ ConnectionStrings:Northwind %>"
            SelectCommand="SELECT [CompanyName], [ContactName] FROM [Customers]" />
    </ContentTemplate>
</asp:UpdatePanel>
```

As you can see, there is nothing special in it. The UpdatePanel is a standard server-side control with a ContentTemplate child element that can contain any additional controls, and those controls are automatically Ajax-enabled by the UpdatePanel. You can build and try it in a browser, and you will see the much more user-friendly behavior of the page.

To further enhance the user experience, you can drag an UpdateProgress control onto the page and enter any text as its content. Then, do not forget to go to the Properties window and set the AssociatedUpdatePanelID property to point to the previously used UpdatePanel, or do the same in markup like this:

```xml
<asp:UpdateProgress runat="server" AssociatedUpdatePanelID="up">
    <ProgressTemplate>
        Refreshing...
    </ProgressTemplate>
</asp:UpdateProgress>
```

However, if you try it now, the UpdateProgress is not displayed, because the response from the server returns quickly. You can simulate network latency or slow response rendering by adding the following sleep to the Page_Load event handler on the server:

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    System.Threading.Thread.Sleep( 3000 );
}
```

You can even set the DisplayAfter property of the UpdateProgress to 0 to force to display its content immediately when an asynchronous request begins.

This is the basic use of the ScriptManager, the UpdatePanel, and the UpdateProgress controls. However, all these controls have additional properties (not covered here) that enable you to address more complex scenarios with them (such as calling web services or connecting multiple UpdatePanels to each other). Because they are standard ASP.NET web controls, you can modify their properties, subscribe to their events, and call their methods from code behind. Additionally, these controls rely heavily on client scripts, and the client framework is written with extensibility in mind, so you can handle events or modify properties on the client side as well.

## Refactoring the Framework Libraries

Let's change focus for a moment and look into the rendered HTML code that is sent to the client in the previous example. If you compare the markup of the original page in the View Source dialog of the browser with the Ajax-enabled version, you can clearly see that a bunch of <script> tags are added to the page. These script references are added automatically by the ScriptManager control.

In previous versions of the Framework, the default behavior of the ScriptManager was to automatically add references to the Microsoft Ajax Library, and although the ScriptManager can be very handy even if you do not use the client-side Library, you had no opt-out of this feature. Because the Library was implemented in monolithic (and relatively large) JavaScript files, the side effect was a significantly larger page size, even if the application did not use the client library.

In the new 4.0 version, both of these pain points are addressed. The Microsoft Ajax Library is now implemented in the form of split script files, and you can choose which subset of the framework your code relies on. You can fine-tune the ScriptManager via its new MicrosoftAjaxMode property. This property can have one of the following values:

- Enabled — All scripts of the Microsoft Ajax Library are included. For compatibility reasons, this is the default behavior.

- Disabled — If you do not use the Microsoft Ajax Library, you can set the MicrosoftAjaxMode property to Disabled, and the ScriptManager will not render any script reference into the page.

- Explicit – If you set the MicrosoftAjaxMode property to Explicit, you must manually add all references. Because dependencies are not automatically resolved, you must ensure that you include all scripts that have dependencies to each other in the order they reference each other.

In Explicit mode, the following script names are available:

- MicrosoftAjaxCore.js
- MicrosoftAjaxComponentModel.js
- MicrosoftAjaxSerialization.js
- MicrosoftAjaxGlobalization.js
- MicrosoftAjaxHistory.js
- MicrosoftAjaxNetwork.js
- MicrosoftAjaxWebForms.js
- MicrosoftAjaxWebServices.js
- MicrosoftAjaxApplicationServices.js
- MicrosoftAjaxTemplates.js (new for ASP.NET Ajax 4)
- MicrosoftAjaxAdoNet.js (new for ASP.NET Ajax 4)

Figure 19-3 shows the dependencies between the split script files.

![](img/82380937858cf194794c233587bd3c1e_886_0.png)

FIGURE 19-3: Microsoft Ajax Library scripts and their dependencies

As an example, if you would like to call the TimeService.asmx web service, but you do not use templates, globalization, history, and so on, then you can configure the ScriptManager like this:

```xml
<asp:ScriptManager ID="ScriptManager1" runat="server"
    EnablePartialRendering="False"
    MicrosoftAjaxMode="Explicit">
    <CompositeScript>
        <Scripts>
            <asp:ScriptReference Name="MicrosoftAjaxCore.js" />
            <asp:ScriptReference Name="MicrosoftAjaxSerialization.js" />
            <asp:ScriptReference Name="MicrosoftAjaxNetwork.js" />
            <asp:ScriptReference Name="MicrosoftAjaxWebServices.js" />
        </Scripts>
```
