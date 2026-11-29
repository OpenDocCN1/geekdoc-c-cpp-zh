```
<tr>
<td>Select the expert:</td>
<td>
<asp:DropDownList ID="ExpertList" runat="server" AutoPostBack="true"
OnSelectedIndexChanged="ExpertList_SelectedIndexChanged" />
</td>
</tr>
</table>
```

The CascadingDropDown attached to the ExpertList control initiates a postback as soon as you
select an item. For security purposes, it is verified that arguments to postback or callback events
originate from the server control that originally rendered them. In the case of CascadingDropDown
control, this verification would fail unless you turn off event validation:

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
Inherits="FindAnExpertDemo.Default" EnableEventValidation="false" %>
```

> Setting the EnableEventValidation property to false is not recommended
> because of security reasons. However, to be able to use the CascadingDropDown
> extender in Ajax Control Toolkit Beta 0911, this is the easiest way to allow a
> postback from the extender. Hopefully, this issue will be solved in one of the next releases.

Now, you can build and run the modified application. Do not
forget to set Default.aspx as the startup page. As shown in
Figure 20-4, when you start the application, you see both drop-
down lists contain the “Please Select an ...” value, and the
second list is disabled, because before you can select an expert,
you must select an expertise.

![](bbox=[0.68, 0.52, 0.95, 0.61])

When you select a real item in the expertise list, the expert list is
populated accordingly, as shown in Figure 20-5.

When you select an item, the postback is executed. But because
the ExpertList_SelectedIndexChanged method’s body is
commented out, nothing is changed on the page as a result of the
postback. This postback could also be done asynchronously using
the UpdatePanel control, which is part of the standard ASP.NET
Ajax Extensions and not part of the Toolkit.

![](bbox=[0.68, 0.65, 0.95, 0.75])

# Using an UpdatePanel

There is a <table> element in Default.aspx that holds a Label and an Image control to show
the description and the photo of the selected expert, respectively. You can wrap this table into an
UpdatePanel control and define a trigger for it so that any events related to the ExpertList control
will be handled asynchronously. These events also will refresh the content within the UpdatePanel.
Listing 20-6 shows the full source of the Default.aspx file after adding the UpdatePanel.