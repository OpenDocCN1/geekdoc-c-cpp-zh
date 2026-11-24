MultiView control doesn't provide a built-in user interface. The Wizard control is just that—a MultiView control plus some wizard-like predefined user interface (UI) blocks. I'll cover the Wizard control in great detail later in the chapter.

# Cross-Page Postings

The ASP.NET framework offers a built-in mechanism to override the normal processing cycle and let the page post to another, distinct page. In general, postbacks occur in either of two ways—through a submit button or via script. The client browser usually takes on any post conducted through a button and automatically points to the page that the action attribute of the posting form indicates. A lot more of flexibility is possible when the post occurs via script.

In ASP.NET, however, you can also configure certain page controls—in particular, those that implement the IButtonControl interface—to post to a different target page. This is referred to as cross-page posting.

# Posting Data to Another Page

Authoring a Web page that can post data to another page requires only a couple of steps. First, you choose the controls that can cause the postback and set their PostBackUrl property. A page can include one or more button controls and, generally, any combination of button controls and submit buttons. Notice that in this context a button control is any server control that implements IButtonControl. (I fully covered the IButtonControl interface in Chapter 6.)

The following code snippet shows how to proceed:

```
<form id="form1" runat="server">
<asp:textbox runat="server" id="Keyword" />
<asp:button runat="server" id="buttonPost"
Text="Click"
PostBackUrl="search.aspx" />
</form>
```

When the PostBackUrl property is set, the ASP.NET runtime binds the corresponding HTML element of the button control to a new JavaScript function. Instead of using our old acquaintance __doPostBack, it uses the new WebForm_DoPostBackWithOptions function. The button renders the following markup:

```
<input type="submit" name="buttonPost" id="buttonPost"
value="Click"
onclick="javascript:WebForm_DoPostBackWithOptions(
new WebForm_PostBackOptions("buttonPost", "",
false, "", "search.aspx", false, false))" />
```

As a result, when the user clicks the button, the current form posts its content to the specified target page. What about the view state? When the page does cross-page posting, a new hidden field is also created—the __PREVIOUSPAGE field.