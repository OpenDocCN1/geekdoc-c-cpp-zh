# View state concepts

+   - View state is an ASP.NET feature that provides for retaining the values of page and control properties that change from one execution of a page to another.
+   - Before ASP.NET sends a page back to the client, it determines what changes the program has made to the properties of the page and its controls. These changes are encoded in a string that's assigned to the value of a hidden input field named __VIEWSTATE.
+   - When the page is posted back to the server, the __VIEWSTATE field is sent back to the server along with the HTTP request. Then, ASP.NET retrieves the property values from the __VIEWSTATE field and uses them to restore the page and control properties.
+   - ASP.NET also uses view state to save the values of the page properties it uses, such as IsPostBack.
+   - View state is not used to restore data entered by a user into a text box or any other input control unless the control responds to change events.
+   - If view state is enabled for a data-bound control, the control will not be bound again when the page is reposted. Instead, the control's values will be restored from view state.

# Two cases when you may want to disable view state

+   - When restoring the control properties for a page affects the way you want the form to work, you may want to disable view state for one or more controls.
+   - When the size of the view state field gets so large that it affects performance, you may want to disable view state for one or more controls or for an entire page.

# How to disable view state

+   - To disable view state for a control, set the control's EnableViewState property to False.
+   - To disable view state for an entire page, set the EnableViewState property of the Page directive to False. That disables view state for all the controls on the page.
+   - To disable view state for the entire application, set the EnableViewState attribute of the pages element in the system.web element of the Web.config file to False.

# How to enable view state for selected controls

+   - Set the EnableViewState property of the page and the controls whose view state you want to enable to True.
+   - Set the ViewStateMode property of the Page directive to Disabled.
+   - Set the ViewStateMode property of the selected controls to Enabled.

# How to determine the size of view state for a page

+   - Enable the page's trace feature by setting the Trace attribute of the Page directive to True as described in chapter 5. Then, scroll down to the Control Tree section of the trace output to see the number of bytes of view state used by the page and its controls.