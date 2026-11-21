
## A Timer control in Design view

![](img/5851b0288f4f8850a77a096ee3768af3_740_0.png)

## Two attributes of the Timer control

| Attribute | Description |
| :--- | :--- |
| Interval | Determines how often in milliseconds the control triggers an asynchronous postback. The default value is 60,000 milliseconds (60 seconds). |
| Enabled | Determines whether a postback occurs when the time specified by the Interval attribute elapses. The default is True. You might set this attribute to False if you include more than one Timer control in the same panel, but you want only one to initiate a postback at any given time. |

## The aspx code for an UpdatePanel control with a Timer control

```xml
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
        <asp:Timer ID="Timer1" runat="server" Interval="10000">
        </asp:Timer>
    </ContentTemplate>
</asp:UpdatePanel>
```

## Description

- The Timer control should be placed inside the ContentTemplate element of the UpdatePanel control that is updated when the timer triggers an asynchronous postback.
- Setting the value of the Interval attribute too small can cause an increase in the load on the web server and an increase in the amount of traffic to the web server.
- The accuracy of the Timer control is determined by the accuracy of the JavaScript implementation in the user's web browser.

## How to use the UpdateProgress control

The UpdateProgress control displays information to the user when an asynchronous postback is in progress. You code this information within the ProgressTemplate element of the control as shown in figure 22-10. Here, the information consists of text, but you can include images or controls as well. Note that this text is displayed only when an asynchronous postback is taking place. Otherwise, it’s hidden.

The DynamicLayout attribute of the UpdateProgress control determines how space is allocated for the content of the control. By default, space is allocated only when the content is being displayed. That means that any elements on the page that appear after the UpdateProgress control are shifted down when the content is being displayed and shifted back up when the content is hidden again. If that’s not what you want, you can allocate space for the content even when it isn’t being displayed by setting the DynamicLayout attribute to False. It’s up to the developer to determine which layout works best for the page.

In some cases, an asynchronous postback happens so quickly that the content of the UpdateProgress control flickers on the screen. To prevent that from happening, you can set the DisplayAfter attribute to determine how long the control should wait after the asynchronous postback starts to display its content. By default, this attribute is set to 0.5 seconds. Then, if the postback takes longer than that to complete, the content of the UpdateProgress control is displayed on the page.

In most cases, you’ll code the UpdateProgress control within an UpdatePanel control as shown in this figure. Then, its content is displayed only when an asynchronous postback occurs on that panel. However, you can also code an UpdateProgress control outside an UpdatePanel control. Then, you can set its AssociatedUpdatePanelID attribute to the ID of the panel you want to use it with. Or, you can omit this attribute, in which case its content is displayed anytime an asynchronous postback occurs.

## An UpdateProgress control in Design view

![](img/5851b0288f4f8850a77a096ee3768af3_742_0.png)

## Three attributes of the UpdateProgress control

| Attribute | Description |
| :--- | :--- |
| DynamicLayout | Determines whether space for the content of the control is dynamically allocated on the page when the content is displayed. The default is True. If set to False, space is allocated for the content even when it is hidden. |
| DisplayAfter | Determines how long in milliseconds after the asynchronous postback has started to display the content. The default is 500 milliseconds (0.5 seconds). This value can prevent the content from flickering when the postback happens quickly. |
| AssociatedUpdatePanelID | The ID of the UpdatePanel control that the control is associated with. |

## The aspx code for an UpdatePanel control with an UpdateProgress control

```xml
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

## An application that uses ASP.NET Ajax

To illustrate how an application that uses Ajax works, the topics that follow present a page in the Shopping Cart application that displays information about the Halloween Store products and keeps track of how many times each product has been viewed.

## The View Products page

Figure 22-11 presents the View Products page of the Shopping Cart application. To start, this page displays the products in a selected category in a GridView control. This part of the web page works like the Product List application you saw in chapter 13, but it's Ajax-enabled. This means that when the user selects a category in the drop-down list, the products for that category will be displayed in the GridView control without reloading the whole page.

Below the GridView control is a DetailsView control that displays product details when a user clicks the View link for a product. To the right of both of these controls is another GridView control that displays how many times each product has been viewed, and below this GridView control is an update progress control.

These controls are placed inside two UpdatePanel controls. The first one includes the GridView control for the products and the DetailsView control for the selected product. The second panel includes the GridView control for the most viewed products and the update progress control contains an animated “spinner” image and a “Loading...” message.

Although the drop-down list and the Clear Selection button aren’t inside an update panel, the drop-down list is set as a trigger for the first panel. This means that the drop-down list causes an asynchronous postback. In contrast, the button causes a regular postback.

As you will see, the data for the most viewed products is stored in application state. If you wanted to have a permanent record of this data, you would need to save it in a persistent data store such as a database.

## The View Products page

![](img/5851b0288f4f8850a77a096ee3768af3_744_0.png)

## Description

- The View Products page is a variation of the Product List application you saw in chapter 13. It lets users view more details of a product, and also keeps track of how many times each product has been viewed. The product view information is stored in an application state variable.
- This page uses two UpdatePanel controls. The first one contains the GridView control that displays the products and the DetailsView control that displays the selected product.
- The second UpdatePanel control contains the GridView control that displays the number of product views and an UpdateProgress control that displays an animated spinner image and a message while a selected product is being retrieved.
- The drop-down list and the Clear Selection button aren't coded inside an UpdatePanel control. However, the drop-down list is set as a trigger for the first panel, which causes an asynchronous postback. In contrast, the Clear Selection button causes a regular postback.
- The second update panel is triggered by a change in the index of the GridView control that's in the first panel.
