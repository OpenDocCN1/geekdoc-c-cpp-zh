+   In Source view, IntelliSense and snippets help you enter the tags and attributes for HTML elements and web server controls. In Design view, the Toolbox makes it easy to add web server controls to a form and the Properties window helps you set the properties for the controls.

+   ASP.NET provides validation controls that provide for both client-side and server-side data validation. For client-side validation, JavaScript must be enabled in the user’s browser, but most browsers have it enabled.

+   When unobtrusive validation is used for a web site, ASP.NET will use a JavaScript library called jQuery for the validation. That option is on by default when you start a new web site.

+   Visual Studio provides a Code Editor with IntelliSense and snippets that makes it easier to enter the C# statements for the event handlers and other methods that a web site requires.

+   Three of the page events that can trigger an event handler are the Init, Load, and PreRender events. The first two are raised when a page is posted back to the server. The last one is raised right before the HTML is generated for a page.

+   Four of the server control events that can trigger an event handler are the Click event for a button, the TextChanged event for a text box, the CheckedChanged event for a check box or radio button, and the SelectedIndexChanged event for a list.

+   The IsPostBack property of a page can be used to tell whether a page is being posted back from a browser or loaded for the first time. The IsValid property of a page can be used to tell whether the validation controls have found that all of the entries are valid.

+   If you try to run a web form that has syntax errors in the C# code, Visual Studio stops compiling the assembly and displays the errors in an Error List window.

+   An exception occurs when ASP.NET can’t execute one of the statements in the C# code, even though it compiles without error. Then, you need to stop the application, find the cause of the exception, and fix it.

+   If you view the source code while a page is displayed in a browser, you can see the hidden fields that are used for view state, the scripts that are used for data validation, and the HTML that’s generated for the server controls.