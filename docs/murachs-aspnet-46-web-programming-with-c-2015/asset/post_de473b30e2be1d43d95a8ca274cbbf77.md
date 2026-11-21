
## Two properties of the UpdatePanel control

| Property | Description |
|---|---|
| ChildrenAsTriggers | Determines if the controls in a panel trigger the content of the panel to be updated when a control causes a postback. The default is True. |
| UpdateMode | Determines when the content of a panel is updated. If set to Always, the panel is updated whenever a postback occurs. If set to Conditional, the panel is updated only when one of its own triggers causes a postback. A nested UpdatePanel control is always updated when its parent UpdatePanel control is updated. The default is Always. |

## The starting aspx code for an UpdatePanel control

```
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
    </ContentTemplate>
</asp:UpdatePanel>
```

## The aspx code for an UpdatePanel control that specifies triggers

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

## Compatibility issues with other controls

- The GridView and DetailsView controls can’t be used in an update panel if you set their EnableSortingAndPagingCallbacks properties to True.
- A FileUpload control can only be used as a postback trigger for an update panel.

## Description

- The ContentTemplate element of an UpdatePanel control contains the controls that are updated during an asynchronous postback. UpdatePanel controls can be nested.
- You can use the Triggers element to specify controls that cause the panel to be updated. The AsyncPostBackTrigger element identifies a control inside or outside of the UpdatePanel control that triggers an asynchronous postback. The PostBackTrigger element identifies a control inside the UpdatePanel control that triggers a full postback.

## How to use the Timer control

The Timer control triggers a periodic asynchronous postback. This control is typically placed inside the ContentTemplate element of the UpdatePanel control that's updated when the postback occurs. If it isn't placed inside an UpdatePanel control, it triggers a full postback of the entire page.

Figure 23-9 illustrates how the Timer control works. To start, you can determine how often an asynchronous postback occurs by setting the Interval property of the control. This property is measured in milliseconds. In the example in this figure, the Interval property is set to 10,000, or 10 seconds.

When you set the Interval property, you should be careful not to specify a value that's too small. If you do, it can cause a severe load on the server, particularly when many people have the page displayed. A value of 5,000 to 10,000 milliseconds is probably the smallest value you would want to use under most circumstances.

Also, you shouldn't expect the timer to be too accurate. That's because it's controlled by the timing mechanisms available to JavaScript in the web browser, and these mechanisms can be off by several hundred milliseconds.

If you need to, you can have two or more Timer controls on the same page. In most cases, you'll place these controls in different update panels. Then, you'll typically set the UpdateMode property of the UpdatePanel controls to Conditional so the Timer in one panel won't trigger the update of another panel.

Although you can use two or more Timer controls in the same update panel, there's usually no need to do that. Instead, if you need an update panel to refresh at different rates depending on what's happening in the web page, you can use a single Timer control and change its Interval property. If you want to use two or more Timer controls with preset intervals, however, you can use the Enabled property of the controls to determine which control is used at any given time.

## A Timer control in Design view

![](img/5cb033197cf93d63092d2de16fc45438_842_0.png)

## Two properties of the Timer control

| Property | Description |
| :--- | :--- |
| Interval | Determines how often in milliseconds the control triggers an asynchronous postback. The default value is 60,000 milliseconds (60 seconds). |
| Enabled | Determines whether a postback occurs when the time specified by the Interval property elapses. The default is True. You might set this property to False if you include more than one Timer control in the same panel, but you want only one to initiate a postback at any given time. |

## The aspx code for an UpdatePanel control with a Timer control

```
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
        <asp:Timer ID="Timer1" runat="server" Interval="10000">
        </asp:Timer>
    </ContentTemplate>
</asp:UpdatePanel>
```

## Description

- The Timer control should be placed inside the ContentTemplate element of the UpdatePanel control that is updated when the timer triggers an asynchronous postback.
- Setting the value of the Interval property too small can cause an increase in the load on the web server and an increase in the amount of traffic to the web server.
- The accuracy of the Timer control is determined by the accuracy of the JavaScript implementation in the user's web browser.

## How to use the UpdateProgress control

The UpdateProgress control displays information to the user when an asynchronous postback is in progress. You code this information within the ProgressTemplate element of the control as shown in figure 23-10. Here, the information consists of text, but you can include images or controls as well. Note that this information is displayed only when an asynchronous postback is taking place. Otherwise, it’s hidden.

The DynamicLayout property of the UpdateProgress control determines how space is allocated for the content of the control. By default, space is allocated only when the content is being displayed. That means that any elements on the page that appear after the UpdateProgress control are shifted down when the content is being displayed and shifted back up when the content is hidden again. If that’s not what you want, you can allocate space for the content even when it isn’t being displayed by setting the DynamicLayout property to False. It’s up to the developer to determine which layout works best for the page.

In some cases, an asynchronous postback happens so quickly that the content of the UpdateProgress control flickers on the screen. To prevent that from happening, you can set the DisplayAfter property to determine how long the control should wait after the asynchronous postback starts to display its content. By default, this property is set to 0.5 seconds. Then, if the postback takes longer than that to complete, the content of the UpdateProgress control is displayed on the page.

In most cases, you’ll code the UpdateProgress control within an UpdatePanel control as shown in this figure. Then, its content is displayed only when an asynchronous postback occurs on that panel. However, you can also code an UpdateProgress control outside an UpdatePanel control. Then, you can set its AssociatedUpdatePanelID property to the ID of the panel you want to use it with. Or, you can omit this property, in which case its content is displayed whenever any asynchronous postback occurs.

## An UpdateProgress control in Design view

![](img/5cb033197cf93d63092d2de16fc45438_844_0.png)

## Three properties of the UpdateProgress control

| Property | Description |
|---|---|
| DynamicLayout | Determines whether space for the content of the control is dynamically allocated on the page when the content is displayed. The default is True. If set to False, space is allocated for the content even when it is hidden. |
| DisplayAfter | Determines how long in milliseconds after the asynchronous postback has started to display the content. The default is 500 milliseconds (0.5 seconds). This value can prevent the content from flickering when the postback happens quickly. |
| AssociatedUpdatePanelID | The ID of the UpdatePanel control that the control is associated with. |

## The aspx code for an UpdatePanel control with an UpdateProgress control

```
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
        <asp:UpdateProgress ID="UpdateProgress1" runat="server">
            <ProgressTemplate>Updating...Please wait.</ProgressTemplate>
        </asp:UpdateProgress>
    </ContentTemplate>
</asp:UpdatePanel>
```

## Description

- An UpdateProgress control must contain a ProgressTemplate element that defines the content of the control. This content is displayed only while an asynchronous postback is in progress. It is hidden after the asynchronous postback is complete.
