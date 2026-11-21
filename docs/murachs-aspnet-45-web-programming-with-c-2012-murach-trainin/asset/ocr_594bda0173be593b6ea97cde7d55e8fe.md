# # Common properties for web server controls

The first table in figure 2-10 presents the properties for web server controls that you're most likely to use as you develop web forms. If you've worked with Windows controls, you'll notice that many of the properties of the web server controls provide similar functionality. For example, you use the ID property to identify a control that you need to refer to in your C# code, and you can use the Text property to set what's displayed in or on the control.

In contrast, the AutoPostBack, CausesValidation, EnableViewState, and Runat properties are unique to web server controls. As you should already know, the Runat property just indicates that the control must be processed by the web server. The other three properties are more interesting.

The AutoPostBack property determines whether the page is posted back to the server when the user changes the value of the control. Note that this property is only available with certain controls, such as drop-down lists, check boxes, and radio buttons. Also note that this property isn't available with button controls. That's because button controls always either post a page back to the server or display another page.

The CausesValidation property is available for button controls and determines whether the validation controls are activated when the user clicks the button. This lets the browser check for valid data before the page is posted back to the server. You'll learn more about validation controls in a moment.

The EnableViewState property determines whether a server control retains its property settings from one posting to the next. For that to happen, the EnableViewState property for both the form and the control must be set to True. Since that's normally the way you want this property set, True is the default.

The second table in this figure lists four more properties that are commonly used with drop-down lists and list boxes. For instance, you can use the Items collection to add, insert, and remove ListItem objects, and you can use the SelectedValue property to retrieve the value of the currently selected item. Although you can set these properties at design time, they are often set by the C# code in the code-behind file. You'll learn more about these properties when you review the code-behind file for the Future Value form.