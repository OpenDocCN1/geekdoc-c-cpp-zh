# How to use the login controls

Once you've restricted access to some or all of the pages of your web application, you need to allow users with the proper permissions to log in and access the restricted pages. In addition, you may want to provide other features such as allowing users to log out, to create an account by themselves, to recover a forgotten password, or to change a password. You can use the controls in the Login group of the Toolbox to automatically handle these tasks.

# How to use the Login control

Figure 19-8 shows how to create a login page that contains a Login control. When you create a login page, you should name it Login.aspx. That's because ASP.NET looks for a page with this name when it attempts to authenticate a user. Also, since this page is used for the entire application, you usually want to use a simple format so it works equally well for all parts of the application.

Once you've created a page named Login.aspx, you can add all of the login functionality just by adding a Login control to the page. To do that, drag the Login control that's in the Login group of the Toolbox onto the page.

Like most login pages, the Login control includes two text boxes that let the user enter a user name and a password. It also includes a check box that lets the users indicate whether or not they want to be logged in automatically the next time the application is accessed. If the user selects this check box, the application creates a persistent cookie that contains the authentication ticket.

When the user clicks the Log In button within the Login control, the code for the control tries to authenticate the user. It does that by checking to see whether the user name and password are in the membership data store. Then, if the user is authenticated, the code checks the role provider to see whether the user has the proper authorization for the requested page. If so, this code continues by redirecting the browser to that page.

If you set the attributes shown in the example in this figure, the LogIn button is followed by two links. The first one goes to a page that lets the user create a new account. The second one goes to a page that lets the user recover a forgotten password.

If you want to automatically apply formatting to the Login control, you can select the Auto Format command from the control's smart tag menu. Then, you can use the Auto Format dialog box to select a scheme, like the Elegant scheme that's used in this example. To implement the formatting, Visual Studio adds formatting attributes to the aspx code for the control. This feature works similarly for the CreateUserWizard, PasswordRecovery, and ChangePassword controls that are described in the pages that follow.

Although it isn't shown in this figure, a login page should always force the page to use a secure connection. Then, if a hacker manages to intercept a user's user name and password, your application won't be compromised.