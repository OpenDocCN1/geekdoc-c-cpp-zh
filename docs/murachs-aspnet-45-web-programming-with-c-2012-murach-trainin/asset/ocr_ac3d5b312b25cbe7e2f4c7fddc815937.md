# A custom error page in a browser

![](bbox=[0.163, 0.113, 0.843, 0.483])

# Four ways to display a custom error page when an exception occurs

+   - Use try-catch statements to catch exceptions as they occur, then redirect or transfer to a custom error page.
+   - Use the Page_Error method in a code-behind file to catch unhandled exceptions at the page level, then redirect or transfer to a custom error page.
+   - Use the Application_Error method in the global.asax file to catch unhandled exceptions at the application level, then redirect or transfer to a custom error page.
+   - Use the customErrors element of the web.config file to specify custom error pages that are displayed for specific types of HTTP errors.

# Description

+   - If an unrecoverable error occurs, most applications display a custom error page to inform the user that a problem has occurred.
+   - Before the custom error page is displayed, the C# code will often do other processing, like recording the error in an error log or sending an email message to the support staff that lets them know that a problem has occurred.

Figure 20-8 An introduction to custom error handling