There are a couple of points to note about the preceding code. First, notice how the main container for the page is a ScrollViewer. Although you can rely on the browser scrollbar for scrolling large pages in a traditional ASP.NET website, it will not always work when you have large flowing areas of Silverlight content. In the ASPX file that is hosting the control, the Silverlight plug-in has its width and height set to 100 percent. This means that the plug-in will fill in the entire available browser area. This works great until your Silverlight content becomes larger than the available space in the browser window. Because you are using a navigation frame that stretches to fit its internal content, you have no way of knowing in advance how large that content will be.

By placing all the home page controls in a ScrollViewer, you can ensure that the users will be able to scroll through any Silverlight content that is too large to fit in the browser window. The only drawback to this is that now you have two scrollbars visible to the user, which doesn't really look that great. This can be solved by disabling the browser's scrollbar with just a few lines of CSS code in the HTML and body tags of the FitnessTrackerPlus.aspx page that hide any overflow. Listing 3-2 shows the updated FitnessTrackerPlus.aspx page

# LISTING 3-2: FitnessTrackerPlus.aspx

```
<%@ Page Language="C#" AutoEventWireup="true" %>
<%@ Register Assembly="System.Web.Silverlight"
Namespace="System.Web.UI.SilverlightControls" TagPrefix="asp" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
style="height:100%;overflow:hidden;">
<head id="Head1" runat="server">
<title>FitnessTrackerPlus</title>
</head>
<body style="height:100%;margin:0;overflow:hidden;">
<form id="Form1" runat="server" style="height:100%;">
<div style="height:100%;">
<object data="data:application/x-silverlight-2,"
type="application/x-silverlight-2" width="100%" height="100%">
<param name="source"
value="ClientBin/FitnessTrackerPlus.xap"/>
<param name="minRuntimeVersion"
value="3.0.40624.0" />
<param name="autoUpgrade"
value="true" />
</object>
<iframe id="_sl_historyFrame"
style="visibility:hidden;height:0px;width:0px;border:0px">
</iframe>
</div>
</form>
</body>
</html>
```