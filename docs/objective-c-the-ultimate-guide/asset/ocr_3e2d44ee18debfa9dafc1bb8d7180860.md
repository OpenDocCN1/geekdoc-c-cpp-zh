When we launch the program and press the playVideo button, it will halt at the line number where we put the breakpoint. It allows users to assess the current condition of the application when the breakpoint is hit.

It is simple to determine which thread triggered the breakpoint. You can see objects like self, sender, and so on down the bottom, which carry the values of the relevant objects, and we can expand some of these objects to see their state.

Click the continue button (leftmost button) to proceed with the application.

When we launch the program and press the playVideo button, it will halt at the line number where we put the breakpoint. It allows us to assess the current state of the application when the breakpoint is hit.

It is simple to determine which thread triggered the breakpoint. You can see objects like self, sender, and so on down the bottom, which carry the values of the relevant objects, and we can expand some of these objects to see their state.

Click the continue button (leftmost button) to proceed with the application.

# ## BREAKPOINT EXCEPTION

We also have exception breakpoints, which cause an application to halt where the exception occurs. After selecting the debug navigator, we can put exception breakpoints by clicking the Add button. Then we must choose Add Exception Breakpoint.

# ## IN AN IOS APP, WE MAY USE GOOGLE APIs

Some Google services in Objective-C, such as Drive, Gmail, and many more, have public APIs used to build apps that enable users to interact with their data in these services. To use these services, applications must implement one of the OAuth 2.0 client flows to gain user approval and access tokens that provide access to the APIs.

To obtain access tokens for the signed-in user, we may use the Google Sign-In library, which implements the OAuth 2.0 procedure.

Before we begin

We must first finish the basic Google Sign-In integration.

+   1. Determine which scopes have been granted: Before calling a Google API, use the grantedScopes property of GIDGoogleUser to see which scopes have been given to our app.