
## Common check box and radio button properties

| Property | Description |
|---|---|
| Text | The text that's displayed next to the check box or radio button. |
| Checked | Indicates whether the check box or radio button is selected. The default is False. |
| GroupName | The name of the group that the radio button belongs to (not used for check boxes). |

## Three check boxes and two radio buttons in a browser

![](img/5cb033197cf93d63092d2de16fc45438_234_0.png)

## The aspx code for the three check boxes

```
<asp:CheckBox ID="chkNewProducts" runat="server" Text="New products" />
<asp:CheckBox ID="chkRevisions" runat="server" Text="New revisions" />
<asp:CheckBox ID="chkSpecial" runat="server" Text="Special offers" />
```

## C# code that gets the value of the first check box whenever it changes

```
protected void chkNewProducts_CheckedChanged(object sender, EventArgs e)
{
    customer.NewProductInfo = chkNewProducts.Checked;
}
```

## The aspx code for the two radio buttons

```
<asp:RadioButton ID="rdoTwitter" runat="server"
    Checked="True" GroupName="ContactBy" Text="Twitter" />
<asp:RadioButton ID="rdoFacebook" runat="server"
    GroupName="ContactBy" Text="Facebook" />
```

## C# code that gets the value of a radio button when it is turned on

```
protected void rdoTwitter_CheckedChanged(object sender, EventArgs e)
{
    customer.ContactVia = "Twitter";
}
```

## Two if statements that set a value for the checked radio button

```
if (rdoTwitter.Checked) customer.ContactVia = "Twitter";
if (rdoFacebook.Checked) customer.ContactVia = "Facebook";
```

## Description

- A check box displays a single option that the user can either check or uncheck.
- Radio buttons present a group of options from which the user can select just one.
- For a check box, the CheckedChanged event is raised whenever its checked property is changed. For a radio button, this event is raised only when its checked property is changed to checked.
- To determine whether a check box or radio button is selected, test its checked property.

Figure 6-5 How to use check boxes and radio buttons

a customer object to “Twitter”. Then, the second statement tests whether the second button is checked, and it sets the ContactBy property to “Facebook” if it is. Since only one of these buttons can be checked, only one of the conditions in these if statements can be true.

## How to use image and hyperlink controls

Figure 6-6 shows how to use an image control. You’ve seen this control used to display a product image in the Shopping Cart application of chapter 4. To do that, you just set the ImageURL control to the URL of the image that you want displayed.

For user accessibility, though, it’s also good to set the AlternateText property of an image control. That way, an assistive device for a visually-impaired user can read a description of the control.

If you need to set the width or height of an image, you can set the Width or Height property. Otherwise, the image will be displayed at its full size, unless the width or height is specified by CSS. In general, though, the images that you use should be the size that you want, so you shouldn’t have to set their widths or heights. To convert the images to the right size, you can use an image editor.

This figure also shows how to use a hyperlink control. This control navigates to the web page specified in the NavigateUrl property when the user clicks the control. To display text for a hyperlink control, you set the Text property or code the text as content between the start and end tags. Either way, the text is underlined by default, although you can use CSS to change that.

The other alternative is to display an image for a hyperlink. To do that, you set the ImageUrl property to the URL of the image you want to display. Then, the control navigates to the web page that’s specified when the user clicks on the image.

Remember, though, that you shouldn’t use these controls unless the images or links are going to be changed by C# code based on the actions of the user. Otherwise, you should use an HTML img element to display an image and an <a> element for a link.

## Common image properties

| Property | Description |
|---|---|
| ImageUrl | The absolute or relative URL of the image. |
| AlternateText | The text that's used in place of the image if the browser can't display the image. |
| Width | The width of the image. |
| Height | The height of the image. |

## The aspx for an image control

```
<asp:Image ID="imgProduct" runat="server" />
```

## C# code that sets the URL and alternate text of an image control

```
imgProduct.ImageUrl = "Images/Products/" + selectedProduct.ImageFile;
imgProduct.AlternateText = selectedProduct.AlternateText;
```

## Common hyperlink properties

| Property | Description |
|---|---|
| NavigateUrl | The absolute or relative URL of the page that's displayed when the control is clicked. |
| Text | The text that's displayed for the control. |
| ImageUrl | The absolute or relative URL of the image that's displayed for the control. |

## A hyperlink in a browser

![](img/5cb033197cf93d63092d2de16fc45438_236_0.png)

## The aspx for the hyperlink control

```
<asp:HyperLink ID="HyperLink1" runat="server"
NavigateUrl="http://www.murach.com">Go to our website
</asp:HyperLink>
```

## Description

- An *image control* displays a graphic image, typically in GIF (Graphic Interchange Format), JPEG (Joint Photographic Experts Group), or PNG (Portable Network Graphics) format.
- If you don't specify the Height or Width properties of an image control, the image will be displayed at full size or at the size specified by CSS. Most of the time it's best to use CSS rather than the Height and Width properties of the image.
- When a *hyperlink control* is clicked, it navigates to another web page or another location on the same page. The properties let you display either text or an image for the link.

## How to use the file upload control

Figure 6-7 shows how to use a file upload control. This control lets a user upload one or more files to a website. As this figure shows, this control is rendered as a text box that lets the user enter the path of each file to be uploaded, plus a Browse button that displays a dialog box that lets the user locate and select a file so the path is automatically put into the text box.

To upload the selected file or files, you must also provide a separate control that does a postback, like the Upload button in this figure. When the user clicks this button, the page is posted and the paths for the files that have been selected are sent to the server along with the HTTP request.

The first example in this figure shows the aspx code that declares a file upload control and an Upload button. Note here that the file upload control doesn't include a property that specifies where the file should be saved on the server. That's because the file upload control doesn't automatically save the uploaded file. Instead, you must write code that calls the SaveAs method of this control. The second example in this figure shows how to write this code.

Before you call the SaveAs method, you should test the HasFile property to make sure the user has selected a file. If the user has selected a valid file and it was successfully uploaded to the server, the HasFile property will be True. Then, you can use the FileName property to get the name of the selected file, and you can combine the file name with the path where you want the file saved. In this figure, the file is stored in the C:\Uploads directory.

You should know that if the directory you save the file to doesn't exist, ASP.NET throws a DirectoryNotFoundException, which is in the IO namespace. Because of that, You should use a try-catch statement with the code that calls the SaveAs method, as shown in the figure.

To illustrate the use of the PostedFile.ContentLength property, the event handler in this figure uses this property to get the size of the uploaded file. Then, it displays this size in the message for a successful upload.

If you use the AllowMultiple property with the file upload control, the user can select more than one file for uploading. This ASP.NET property gets rendered as the HTML5 multiple attribute. The only major browsers that don't support this attribute are Internet Explorer versions before version 10. But since IE8 and IE9 are still used by a small but significant portion of the market, you may want to put off using the AllowMultiple property until more IE users switch to version 10 or above. For more information about using it and for examples that use it, you can search the Internet.
