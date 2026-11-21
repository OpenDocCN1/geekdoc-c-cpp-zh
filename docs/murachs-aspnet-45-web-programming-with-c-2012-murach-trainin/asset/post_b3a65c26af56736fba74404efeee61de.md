
## How to use the ScriptManagerProxy control

The ScriptManagerProxy control is used to extend the capabilities of a ScriptManager control. The most common scenario for using a ScriptManagerProxy control is when you use a ScriptManager control on a master page and you want to add either JavaScript code or a service proxy to a content page that uses that master page. This is illustrated in figure 22-7. Here, you can see a content page that uses a master page that contains a ScriptManager control.

Unlike the ScriptManager control, you can have more than one ScriptManagerProxy control on a page. However, these controls can’t be used to modify the properties of the ScriptManager control. They can only add additional ScriptReference and ServiceReference elements to a page. As you can see in the second and third examples in this figure, you code these elements just like you do for a ScriptManager control.

## A content page with a ScriptManagerProxy control

![](img/5851b0288f4f8850a77a096ee3768af3_736_0.png)

## The aspx code for the ScriptManagerProxy control

```asp
<asp:ScriptManagerProxy ID="ScriptManagerProxy1" runat="server" />
</asp:ScriptManagerProxy>
```

## The aspx code for a ScriptManagerProxy control that registers scripts

```asp
<asp:ScriptManagerProxy ID="ScriptManager1" runat="server">
<Scripts>
<asp:ScriptReference Path="~/Scripts/SampleScript.js" />
<asp:ScriptReference Assembly="SampleAssembly"
Name="SampleAssembly.SampleScript.js" />
</Scripts>
</asp:ScriptManagerProxy>
```

## The aspx code for a ScriptManagerProxy control that registers a service

```asp
<asp:ScriptManagerProxy ID="ScriptManager1" runat="server">
<Services>
<asp:ServiceReference
Path="http://www.example.com/Services/SampleService.svc" />
</Services>
</asp:ScriptManagerProxy>
```

## Description

- The ScriptManagerProxy control lets you extend the scripting services that are provided by a ScriptManager control. It’s used most often on a content page whose master page contains a ScriptManager control.
- You can have multiple ScriptManagerProxy controls on a page. However, the ScriptManagerProxy controls can’t override the properties of the ScriptManager control.

## How to use the UpdatePanel control

The UpdatePanel control encloses other server controls that are updated during an asynchronous postback. These controls are placed inside the ContentTemplate element of the UpdatePanel control. Then, the controls within this element are updated as a group. Figure 22-8 shows how to use the UpdatePanel control.

When controls are added to an update panel, they are automatically made triggers for the panel. That means that if any of the controls cause an asynchronous postback, the panel is updated. In most cases, that’s what you want. If you don’t want the controls in an update panel to trigger an update, however, you can set the ChildrenAsTriggers attribute of the panel to False. Then, you’ll need to identify the controls that trigger an update in the Triggers element of the UpdatePanel control. I’ll describe this element in just a minute.

As you have learned, you can have as many UpdatePanel controls on a page as you need. In addition, UpdatePanel controls can be nested inside each other. If you nest UpdatePanel controls, you should know that server controls in a child update panel won’t trigger the update of the parent panel. That’s true even if the ChildrenAsTriggers attribute of the panels is set to True.

By default, a panel is updated any time an asynchronous postback occurs on the page. This behavior is controlled by the UpdateMode attribute of the UpdatePanel control, which is set to Always by default. If you want a panel to be updated only when an asynchronous postback is caused by one of the panel’s triggers, you can set the UpdateMode attribute to Conditional. Note that if an UpdatePanel control is nested inside another UpdatePanel control, it is always updated when its parent UpdatePanel control is updated. Also note that if you set the ChildrenAsTriggers attribute to False, you must set the UpdateMode attribute to Conditional or an exception will occur.

You can specify the controls that cause a panel to be updated in the Triggers element of the control, as illustrated in the second example in this figure. Here, the Triggers element includes two asp elements. The AsyncPostBackTrigger element identifies a control that causes an asynchronous postback to occur. In this case, the control is defined outside the update panel. However, you can also use this element for a control that’s defined within an update panel. If necessary, you can use the EventName attribute to name the event that causes the postback. If this attribute is omitted, the postback occurs for the default event of the control.

The second element, PostBackTrigger, names a control inside the update panel that causes a full postback to occur rather than an asynchronous postback. In other words, instead of causing just the panel to be updated, it causes the entire page to be reloaded.

This figure also lists some compatibility issues you may encounter when you use certain controls within an UpdatePanel control. You’ll want to review this list before you use the UpdatePanel control so you’re aware of any potential problems when you use these controls.

## Two attributes of the UpdatePanel control

| Attribute | Description |
|---|---|
| ChildrenAsTriggers | Determines if the controls in a panel trigger the content of the panel to be updated when a control causes a postback. The default is True. |
| UpdateMode | Determines when the content of a panel is updated. If set to Always, the panel is updated whenever a postback occurs. If set to Conditional, the panel is updated only when one of its own triggers causes a postback. A nested UpdatePanel control is always updated when its parent UpdatePanel control is updated. The default is Always. |

## The starting aspx code for an UpdatePanel control

```asp
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
    </ContentTemplate>
</asp:UpdatePanel>
```

## The aspx code for an UpdatePanel control that specifies triggers

```asp
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
        <asp:Button ID="Button2" runat="server" Text="Add" />
    </ContentTemplate>
    <Triggers>
        <asp:AsyncPostBackTrigger ControlID="Button1" EventName="Click" />
        <asp:AsyncPostBackTrigger ControlID="Button2" />
    </Triggers>
</asp:UpdatePanel>
```

## Compatibility issues with other controls

- The GridView and DetailsView controls can't be used in an update panel if you set their EnableSortingAndPagingCallbacks attributes to True.
- The TreeView control can't be used in an update panel if you enable callbacks that are not part of an asynchronous postback, set its styles directly as control attributes, or set the EnableClientScript attribute to False.
- The Menu control can't be used if you set its styles directly as control attributes.
- A FileUpload control can only be used as a postback trigger for an update panel.
- The Login, PasswordRecovery, ChangePassword, and CreateUserWizard controls can only be used if you convert their contents to editable templates.

## Description

- The ContentTemplate element of an UpdatePanel control contains the controls that are updated during an asynchronous postback. UpdatePanel controls can be nested.
- You can use the Triggers element to specify the controls that cause the panel to be updated. The AsyncPostBackTrigger element identifies a control inside or outside of the UpdatePanel control that triggers an asynchronous postback. The PostBackTrigger element identifies a control inside the UpdatePanel control that triggers a full postback.

## How to use the Timer control

The Timer control triggers a periodic asynchronous postback. This control is typically placed inside the ContentTemplate element of the UpdatePanel control that's updated when the postback occurs. If it isn't placed inside an UpdatePanel control, it triggers a full postback of the entire page.

Figure 22-9 illustrates how the Timer control works. To start, you can determine how often an asynchronous postback occurs by setting the Interval attribute of the control. This attribute is measured in milliseconds. In the example in this figure, the Interval attribute is set to 10,000, or 10 seconds.

When you set the Interval attribute, you should be careful not to specify a value that's too small. If you do, it can cause a severe load on the server, particularly when many people have the page displayed. A value of 5,000 to 10,000 milliseconds is probably the smallest value you would want to use under most circumstances.

Also, you shouldn't expect the timer to be too accurate. That's because it's controlled by the timing mechanisms available to JavaScript in the web browser, and these mechanisms can be off by several hundred milliseconds.

If you need to, you can have two or more Timer controls on the same page. In most cases, you'll place these controls in different update panels. Then, you'll typically set the UpdateMode attribute of the UpdatePanel controls to Conditional so the Timer in one panel won't trigger the update of another panel.

Although you can use two or more Timer controls in the same update panel, there's usually no need to do that. Instead, if you need an update panel to refresh at different rates depending on what's happening in the web page, you can use a single Timer control and change its Interval attribute. If you want to use two or more Timer controls with preset intervals, however, you can use the Enabled attribute of the controls to determine which control is used at any given time.
