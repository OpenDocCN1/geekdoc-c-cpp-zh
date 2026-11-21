
## Common attributes for Button, LinkButton, and ImageButton controls

| Attribute | Description |
| :--- | :--- |
| Text | (Button and LinkButton only) The text displayed by the button. For Button and LinkButton controls, the text can be coded as content between the start and end tags as the value of the Text attribute. |
| ImageUrl | (ImageButton only) The image displayed for the button. |
| AlternateText | (ImageButton only) The text displayed if the browser can't display the image. |
| CausesValidation | If True (the default), page validation occurs when the button is clicked. |
| CommandName | An object that's passed to the Command event when a user clicks the button. |
| CommandArgument | An object that's passed to the Command event when a user clicks the button. |
| PostBackUrl | The URL of the page that is requested when the user clicks the button. |

## Button, LinkButton, and ImageButton controls

![](img/5851b0288f4f8850a77a096ee3768af3_228_0.png)

## The aspx for the three buttons

```
<asp:Button ID="btnAdd" runat="server" Text="Add to Cart"
OnClick="btnAdd_Click" />
<asp:LinkButton ID="lbnCheckOut" runat="server"
PostBackUrl="~/CheckOut.aspx">Check Out</asp:LinkButton>
<asp:ImageButton ID="ibnCart" runat="server" AlternateText="Cart"
ImageUrl="~/Images/cart.gif" PostBackUrl="~/Cart.aspx" />
```

## An event handler for the Click event of a button control

```
protected void btnAdd_Click(object sender, EventArgs e)
{
    this.AddInvoice();
    Response.Redirect("~/Confirmation.aspx");
}
```

## Description

- The button, link button, and image button controls are submit buttons.
- If the PostBackUrl attribute isn't coded for one of these buttons, the page is posted back to the server when the button is clicked, and the Click and Command events are raised. You can code event handlers for either or both of these events.
- If the PostBackUrl attribute is coded for one of these buttons, the page specified in the PostBackUrl attribute is loaded and executed.
- Two arguments are passed to the Click event handler: sender and e. Sender is the control that the user clicked, and e contains information about the events. For instance, the X and Y properties return the X and Y coordinates for where on the image the user clicked.

## How to use the Command event

Figure 6-9 shows how you can use the Command event to process a group of button controls with a single event handler. Like the Click event, this event receives both a sender argument and an e argument. In this case, though, the e argument represents a CommandEventArgs object.

The two properties of the CommandEventArgs class are shown in this figure. You can use these properties to get the CommandName and CommandArgument properties of a control. When you create a button control, you can set the CommandName and CommandArgument properties to any string value. Then, you can test them in the Command event handler to determine how the application should respond when the user clicks the button.

The example in this figure illustrates how this works. The first part of the example shows the aspx code for four button controls. Note here that a different CommandName value is assigned to each button. Note too that the same event handler is named in the OnCommand attributes. That way, the same event handler will handle the Command event of all four controls. Although you can also assign CommandArgument values to each control, that isn't needed for this example.

The second part of this example shows an event handler that processes the Command event of all four controls. To do that, it uses a switch statement that tests the value of the CommandName property of the e argument, and calls a different method for each value. Since this value indicates which button was clicked, the effect is to call the right method for the button that was clicked.

## Properties of the CommandEventArgs class

| Property | Description |
|---|---|
| CommandName | The value in the CommandName property for the control that generated the Command event. |
| CommandArgument | The value in the CommandArgument property for the control that generated the Command event. |

## Four buttons in a browser

![](img/5851b0288f4f8850a77a096ee3768af3_230_0.png)

## The aspx for the four buttons with CommandName attributes

```
<asp:Button ID="btnFirst" runat="server" Text="<<"
CommandName="First" OnCommand="NavigationButtons_Command" />
<asp:Button ID="btnPrevious" runat="server" Text="<"
CommandName="Previous" OnCommand="NavigationButtons_Command" />
<asp:Button ID="btnNext" runat="server" Text=">"
CommandName="Next" OnCommand="NavigationButtons_Command" />
<asp:Button ID="btnLast" runat="server" Text=">>"
CommandName="Last" OnCommand="NavigationButtons_Command" />
```

## An event handler for the Command events of the buttons

```
protected void NavigationButtons_Command(object sender, CommandEventArgs e)
{
    switch (e.CommandName)
    {
        case "First":
            this.GoToFirstRow();
            break;
        case "Previous":
            this.GoToPreviousRow();
            break;
        case "Next":
            this.GoToNextRow();
            break;
        case "Last":
            this.GoToLastRow();
            break;
    }
}
```

## Description

- The Command event is raised whenever a user clicks a button control. It can be used instead of the Click event when you want to use one event handler for a group of buttons.
- The e argument that's passed to a Command event handler is a CommandEventArgs object. It has properties for the CommandName and CommandArgument properties of the control that was clicked.
- When a button is clicked, the Click event is raised before the Command event.

## How to use the list controls

If you look back to figure 6-1, you can see that ASP.NET provides five different list controls. The topics that follow will show you how to use them.

## How to create drop-down lists and list boxes

Figure 6-10 presents the attributes for creating drop-down lists and list boxes as well as the items that they contain. To illustrate, the aspx code in this figure creates a list box with four list items that lets the user select more than one item. Also, the first item in the list is selected when the list is rendered in a browser.

Note here that the Value attribute for a form only has to be coded when the value is different from the content for the list item. That’s true for the third item in the list because it’s content is “Text Message” and its value is “Text”. In contrast, the values for the other three controls are the same as their content so the Value attributes aren’t required.

After you add any list control to a form, you can use the Collection Editor to add the items for the control. In fact, the items in the aspx code were generated from the items in the Collection Editor in this figure. The easiest way to start the Collection Editor for a list control is to click on the control’s smart tag and select Edit Items.

When you first display the ListItem Collection Editor, the list is empty. Then, you can click the Add button below the Members list to add an item to the list. When you do, the item appears in the Members list and its properties appear in the Properties list. The first property lets you disable a list item so it doesn’t appear in the list. The other three properties correspond to those in the second table in this figure. When you set the Text property for an item, the Value property defaults to the same value, but you can change that if that isn’t what you want.

## Common attributes of list box controls

| Property | Description |
|---|---|
| Rows | Specifies the number of items that are displayed in a list box at one time. If all of the items can't be displayed, a scroll bar is added to the list box. |
| SelectionMode | Indicates whether a list box allows one (Single) or more (Multiple) selections. |

## Common attributes of list items

| Property | Description |
|---|---|
| Text | The text that's displayed for the list item. |
| Value | A string value associated with the list item. |
| Selected | Indicates whether the item is selected. |

## The aspx for a list box

```
<asp:ListBox ID="ListBoxContactVia" runat="server" SelectionMode="Multiple">
    <asp:ListItem Selected="True">Twitter</asp:ListItem>
    <asp:ListItem>Facebook</asp:ListItem>
    <asp:ListItem Value="Text">Text Message</asp:ListItem>
    <asp:ListItem>Email</asp:ListItem>
</asp:ListBox>
```

## The Collection Editor for creating and editing lists

![](img/5851b0288f4f8850a77a096ee3768af3_232_0.png)

## Description

- A drop-down list lets the user select one item in the list. A list box lets the user select one or more items in the list.
- To use the Collection Editor to add or edit the items in any list control, select Edit Items from the smart tag menu for the control. Or, select the control and then click the ellipsis button that appears when you select the Items property in the Properties window.
