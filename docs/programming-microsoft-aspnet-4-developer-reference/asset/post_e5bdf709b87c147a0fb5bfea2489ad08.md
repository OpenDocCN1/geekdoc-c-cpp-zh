
| Name | Description |
| :--- | :--- |
| PostBackUrl | Indicates the URL that will handle the postback triggered through the button control. This feature is known as cross-page postback. |
| Text | Gets or sets the caption of the button. |
| ValidationGroup | Gets or sets the name of the validation group that the button belongs to. |

In addition to the properties defined by the IButtonControl interface, the Button class features two properties for handling the steps following the user's clicking. The properties are OnClientClick and UseSubmitBehavior. The former lets you define the name of the JavaScript function to run when the client-side onclick event is fired. The following two statements are perfectly legal and equivalent:

```
Button1.OnClientClick = "ShowMessage()";
Button1.Attributes["onclick"] = "ShowMessage()";
```

The OnClientClick property is also available on LinkButton and ImageButton controls.

By default, the Button class is rendered through an <input type=submit> tag. In this way, it takes advantage of the browser's submit mechanism to post back. The UseSubmitBehavior property allows you to change the default behavior. Set the UseSubmitBehavior property to false and the control will render out through an <input type=button> tag. Also in this case, though, the Button control remains a postback button. When UseSubmitBehavior is false, the control's onclick client event handler is bound to a piece of JavaScript code (the __doPostBack function) that provides the ASP.NET postback mechanism just like for LinkButton or ImageButton controls.

> **Important** Buttons are not the only controls that can trigger a postback. Text boxes and check boxes (plus a few more data-bound list controls, which you'll see in Chapter 10) also can start a postback if their AutoPostBack property is set to true. (Note that the default setting is false.) When this happens, the control wires up to a client-side event—onchange for text boxes, and onclick for check boxes—and initiates a postback operation via script. In light of this, virtually any control can be modified to post back.

## HyperLinks

The HyperLink control creates a link to another Web page and is typically displayed through the text stored in the Text property. Alternatively, the hyperlink can be displayed as an image; in this case, the URL of the image is stored in the ImageUrl property. Note that if both the Text and ImageUrl properties are set, the ImageUrl property takes precedence. In this case, the content of the Text property is displayed as a ToolTip when the mouse hovers over the control's area.

The NavigateUrl property indicates the URL the hyperlink is pointing to. The Target property is the name of the window or frame that will contain the output of the target URL.

## Images and Image Buttons

The Image control displays an image on the Web page. The path to the image is set through the ImageUrl property. Image URLs can be either relative or absolute, with most programmers showing a clear preference for relative URLs because they make a Web site inherently easier to move. You can also specify alternate text to display when the image is not available or when the browser doesn't render the image for some reason. The property to use in this case is AlternateText. The image alignment with respect to other elements on the page is set by using the ImageAlign property. Feasible values are taken from the homonymous enum type (for example: ImageAlign.Left, ImageAlign.Middle, and so forth).

The Image control is not a clickable component and is simply limited to displaying an image. If you need to capture mouse clicks on the image, use the ImageButton control instead. The ImageButton class descends from Image and extends it with a couple of events—Click and Command—that are raised when the control is clicked. The OnClick event handler provides you with an ImageClickEventArgs data structure that contains information about the coordinates for the location at which the image is clicked.

The OnCommand event handler makes the ImageButton control behave like a command button. A command button has an associated name that you can control through the CommandName property. If you have multiple ImageButton controls on the same page, the command name allows you to specify which one is actually clicked. The CommandArgument property can be used to pass additional information about the command and the control.

Finally, the ImageMap control deserves a few words. In its simplest and most commonly used form, the control displays an image on a page. However, when a hot-spot region defined within the control is clicked, the control either generates a postback to the server or navigates to a specified URL. The hot spot is a clickable region within the displayed image. The hot spot is implemented with a class that inherits from the HotSpot class. There are three predefined types of hot spots: polygons, circles, and rectangles.

## Check Boxes and Radio Buttons

Check boxes and radio buttons are implemented through the <input> tag and with the type attribute set to checkbox or radio. Unlike the HTML control versions, the Web control versions of check boxes and radio buttons let you specify the associated text as a property. The HTML elements and corresponding HTML controls lack an attribute whose content becomes the text near the check box or radio button. In HTML, to make the text near the check box or radio button clickable, you have to resort to the `<label>` tag with the `for` attribute:

```
<input type="checkbox" id="ctl" />
<label for="ctl">Check me</label>
```

Neither the `HtmlInputCheckBox` nor the `HtmlInputRadioButton` control adds a label, which leaves you responsible for doing that. The counterparts to these Web controls, on the other hand, are not bound to the HTML syntax and do precisely that—they automatically add a `Text` property, which results in an appropriate `<label>` tag. For example, consider the following ASP.NET code:

```
<asp:checkbox runat="server" id="ctl" text="Check me" />
```

It results in the following HTML code:

```
<input type="checkbox" id="ctl" />
<label for="ctl">Check me</label>
```

## Text Controls

The fastest way to insert text in a Web page is through literals—that is, static text inserted directly in the ASPX source. This text will still be compiled to a control but, at least, the number of dynamically created literal controls is the minimum possible because any sequence of consecutive characters are grouped into a single literal. If you need to identify and manipulate particular strings of text programmatically, you can resort to a `Literal` control or, better yet, to the richer `Label` control. Modifiable text requires a `TextBox`.

Over the years, ASP.NET text controls went through a number of minor changes but preserved core functionalities. In particular, I want to mention that the `TextBox` class implements two interfaces as a way to logically group its capabilities. Frankly, this aspect is not that relevant for the ASP.NET developer seeking coding tips and tricks. It makes a good statement, however, about the design of the control and, all in all, represents a good example of programming to learn from and reuse in our own classes. (This is related to one of the core design principle I’ll cover in Chapter 13, “Principles of Software Design”—the Interface Segregation Principle.)

The two interfaces implemented by `TextBox` classes are `ITextControl` and `IEditableTextControl`. The former includes the sole `Text` property and is implemented by `Literal`, `Label`, `TextBox`, and list controls. The latter interface defines the `TextChanged` event and is specific to `TextBox` and list controls.

Speaking of text controls, it is also worth mentioning an accessibility feature of the `Label` control—the `AssociatedControlID` property. The property takes the ID of a control in the page—typically, an input control such as a `TextBox`—that you want to associate with the label. `AssociatedControlID` changes the way the `Label` control renders out. It is a `<span>` tag
