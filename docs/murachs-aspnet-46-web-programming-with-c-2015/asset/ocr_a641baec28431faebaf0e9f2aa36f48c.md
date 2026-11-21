# Common properties of the ScriptManager control

| Property | Description |
| :--- | :--- |
| AsyncPostBackTimeout | Sets the time in seconds before an asynchronous postback times out if there is no response. The default is 90. |
| EnablePageMethods | Determines if static methods on an ASP.NET page that are marked as web methods can be called from client scripts as if they're part of a service. The default is False. |
| EnableScriptLocalization | Determines if the server looks for localized versions of script files and uses them if they exist. The default is True. |
| IsInAsyncPostBack | A read-only Boolean value that is True if the page is currently processing an asynchronous postback. |
| LoadScriptsBeforeUI | Determines if scripts are loaded before or after user interface elements. If False, the user interface may load more quickly but not be functional at first. The default is True. |

# The aspx code for a ScriptManager control

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
</asp:ScriptManager>
```

# The aspx code for a ScriptManager control that registers scripts

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
<Scripts>
<asp:ScriptReference Path="~/Scripts/SampleScript.js" />
<asp:ScriptReference Assembly="SampleAssembly"
Name="SampleAssembly.SampleScript.js" />
</Scripts>
</asp:ScriptManager>
```

# The aspx code for a ScriptManager control
that registers two web services

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
<Services>
<asp:ServiceReference
Path="http://www.example.com/Services/SampleService.svc" />
Path="~/Services/SampleService.asmx" />
</Services>
</asp:ScriptManager>
```

# Description

+   - The Scripts element of a ScriptManager control can contain ScriptReference elements that cause the ScriptManager control to load and manage additional scripts. The ScriptReference elements can load JavaScript code from a file using the Path property or from an assembly using the Assembly and Name properties.
+   - The Services element of a ScriptManager control can contain ServiceReference elements that cause the ScriptManager to create service proxies. To create a WCF service proxy, code a Path property that points to the svc file for the service. To create an ASMX web service proxy, code a Path property that points to the asmx file for the web service.