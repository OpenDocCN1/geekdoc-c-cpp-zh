# Two properties of the UpdatePanel control

| Property | Description |
|---|---|
| ChildrenAsTriggers | Determines if the controls in a panel trigger the content of the panel to be updated when a control causes a postback. The default is True. |
| UpdateMode | Determines when the content of a panel is updated. If set to Always, the panel is updated whenever a postback occurs. If set to Conditional, the panel is updated only when one if its own triggers causes a postback. A nested UpdatePanel control is always updated when its parent UpdatePanel control is updated. The default is Always. |

# The starting aspx code for an UpdatePanel control

```
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
    </ContentTemplate>
</asp:UpdatePanel>
```

# The aspx code for an UpdatePanel control that specifies triggers

```
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
        <asp:Button ID="Button2" runat="server" Text="Add" />
    </ContentTemplate>
    <Triggers>
        <asp:AsyncPostBackTrigger ControlID="Button1" EventName="Click" />
        <asp:PostBackTrigger ControlID="Button2" />
    </Triggers>
</asp:UpdatePanel>
```

# Compatibility issues with other controls

+   - The GridView and DetailsView controls can’t be used in an update panel if you set their EnableSortingAndPagingCallbacks properties to True.
+   - A FileUpload control can only be used as a postback trigger for an update panel.

# Description

+   - The ContentTemplate element of an UpdatePanel control contains the controls that are updated during an asynchronous postback. UpdatePanel controls can be nested.
+   - You can use the Triggers element to specify controls that cause the panel to be updated. The AsyncPostBackTrigger element identifies a control inside or outside of the UpdatePanel control that triggers an asynchronous postback. The PostBackTrigger element identifies a control inside the UpdatePanel control that triggers a full postback.