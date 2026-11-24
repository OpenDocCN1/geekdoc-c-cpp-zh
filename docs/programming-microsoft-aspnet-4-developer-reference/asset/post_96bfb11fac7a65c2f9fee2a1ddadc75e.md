
What is a reasonable size for an ASP.NET page? And for the view state of a page? Let's take a look at a sample page that contains a grid control bound to about 100 records (the Customers table in the Northwind database of SQL Server):

```
<html>
<head runat="server">
    <title>Measure Up Your ViewState</title>
</head>
<script language="javascript">
function ShowViewStateSize() {
    var buf = document.forms[0]["__VIEWSTATE"].value;
    alert("View state is " + buf.length + " bytes");
}
</script>
<body>
    <form id="form1" runat="server">
    <input type="button" value="Show View State Size"
        onclick="ShowViewStateSize()">
    <asp:SqlDataSource ID="SqlDataSource1" runat="server"
        SelectCommand="SELECT companyname, contactname,
        contacttitle
        FROM customers"
        ConnectionString="<%$ ConnectionStrings:LocalNWind %>"
        DataGridID="grid" runat="server" />
    <asp:DataGrid ID="SqlDataSource1" />
    </form>
</body>
</html>
```

In ASP.NET 2.0 and beyond, the total size of the page is about 20 KB. The view state alone, though, takes up about 11 KB. If you port the same page back to ASP.NET 1.x, results are even worse. The whole page amounts to 28 KB, while the view state alone amounts to a burdensome 19 KB. Two conclusions can be drawn from these numbers:

- Starting with ASP.NET 2.0, the view-state field appears to be more compact. And ASP.NET 2.0 was released back in 2005.
- The view state takes up a large share of the downloaded bytes for the page. You won't be too far from the truth if you estimate the view-state size to be about 60 percent of the entire page size.

What can you do about this? First, let's play with some numbers to determine a reasonable goal for view-state size in our applications. All things considered, you should endeavor to keep a page size around 30 KB, to the extent that is possible of course. The ideal size for a view state is around 7 KB; it is optimal if you can keep it down to 3 KB or so. In any case, the view state, regardless of its absolute size, should never exceed 30 percent of the page size.

Note: Where do these numbers come from? "From my personal experience" would perhaps be a valid answer, but it's not necessarily a good or exhaustive one. Let's put it this way: the smallest you can keep a page is the best size. To me, 30 KB looks like a reasonable compromise, because most things can be stuffed into that size. Clearly, if you have 250 items to display, your page size can grow up to 1 MB or so. In the end, having a smaller or larger view state is a design choice and is mostly application-specific.

Within these boundaries, though, a few guidelines can be stated. The most important guideline is not so much that view state should be limited to a few KB, but that it should take a minimal percentage of the overall page size. Which percentage? Being the view-state helper, I'd say no more than 25 percent or 30 percent at the most.

## Programming the View State

By default, the view state is enabled for all server controls; however, this doesn't mean that you strictly need it all the time and for all controls. The use of the view-state feature should be carefully monitored because it can hinder your code. View state saves you from a lot of coding and, more importantly, makes coding simpler and smarter. However, if you find you're paying too much for this feature, drop view state altogether and reinitialize the state of the size-critical controls at every postback. In this case, disabling view state saves processing time and speeds up the download process.

## Disabling View State

You can disable the view state for an entire page by using the EnableViewState attribute of the @Page directive. Although this is not generally a recommended option, you should definitely consider it for read-only pages that either don't post back or don't need state to be maintained.

```
<%@ Page EnableViewState="false" %>
```

A little known aspect of view state programming is that, with the previous setting in place, all controls within the page have view state disabled no matter what their view state settings are. When view state is enabled at the page level, instead, disabling the view state on a control produces the effect of disabling it just on that control.

The net effect of this situation is that if you have 300 controls in a page and just want to have view state enabled on, say, three of them, all that you can do is disable view state on the remaining 297. To make up for this, in ASP.NET 4 a new property has been added to exercise stricter control over view state: the ViewStateMode property. The property accepts three values: Inherit, Enabled, and Disabled. If the value is Inherit, the control gets the setting of its parent. The ViewStateMode property takes precedence over EnableViewState.

## Determining When to Disable View State

Let's briefly recap what view state is all about and what you might lose if you ban it from your pages. View state represents the current state of the page and its controls just before the page is rendered to HTML. It is then serialized to a hidden field and downloaded to the client. When the page posts back, the view state—a sort of call context for the page request—is recovered from the hidden field, deserialized, and used to initialize the server controls in the page and the page itself. However, this is only the first half of the story.

After loading the view state, the page reads client-side posted information and uses those values to override most of the settings for the server controls. Applying posted values overrides some of the settings read from the view state. You understand that in this case, and only for the properties modified by posted values, the view state represents an extra burden.

Let's examine a typical case and suppose you have a page with a text box server control. What you expect is that when the page posts back, the text box server control is automatically assigned the value set on the client. Well, to meet this rather common requirement, you don't need view state. Let's consider the following page:

```
<%@ Page language="c#" %>
<form runat="server">
    <asp:textbox runat="server" viewstatemode="disabled"
        id="TheInput" readonly="false" text="Type here" />
    <asp:textbox runat="server" viewstatemode="disabled"
        id="TextBox" text="Check me" />
    <asp:button runat="server" text="Click" onclick="OnPost" />
</form>
```

Apparently, the behavior of the page is stateful even if view state is disabled for a couple of controls. The reason lies in the fact that you are using two server controls—TextBox and CheckBox—whose key properties—Text and Checked—are updated according to the values set by the user. For these properties, posted values override any setting that view state might have set. As a result, as long as you're simply interested in persisting these properties you don't need view state at all.

Likewise, you don't need view state for all control properties that are set at design-time in the .aspx file and are not expected to change during the session. The following code illustrates this point:

```
<asp:textbox runat="server" id="TextBox1" Text="Some text"
    MaxLength="20" ReadOnly="true" />
```

You don't need view state to keep the Text property of a TextBox up to date; you do need view state to keep up to date, say, ReadOnly or MaxLength, as long as these properties have their values changed during the page lifetime. If the two properties are constant during the page lifetime, you don't need view state for them either.

## So when is view state really necessary?

View state is necessary whenever your page requires that accessory control properties (other than those subject to posted values) are updated during the page lifetime. In this context, “updated” means that their original value changes—either the default value or the value you assign to the property at design time. Consider the following form:

```
<script runat="server">
void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
        theInput.ReadOnly = true;
}
</script>
```

```
<form id="form1" runat="server">
    <asp:textBox runat="server" id="theInput" text="Am I read-only?" />
    <asp:button ID="Button1" runat="server" text="Click" onclick="OnPost" />
</form>
```

When the page is first loaded, the text box becomes read-only. Next, you click the button to post back. If view state is enabled, the page works as expected and the text box remains read-only. If view state is disabled for the text box, the original setting for the ReadOnly property is restored—in this case, false.

In general, you can do without view state whenever the state can be deduced either from the client or from the runtime environment. In contrast, doing without view state is hard whenever state information can’t be dynamically inferred and you can’t ensure that all properties are correctly restored when the page posts back. This is exactly what view state guarantees at the cost of extra bytes when downloading and uploading. To save those bytes, you must provide an alternate approach.

Disabling the view state can also create subtler problems that are difficult to diagnose and fix, especially if you’re working with third-party controls or, in general, controls for which you have source code access. Some ASP.NET controls, in fact, might save to the view state not just properties that are officially part of the programming interface (and that can be set accordingly), but also behavioral properties that serve internal purposes and are marked as protected or even private. Unfortunately, for these controls, you do not have the option of disabling the view state. But ASP.NET comes to the rescue with control state.
