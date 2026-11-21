# How to work with the LoginView and LoginStatus controls

When you start an application from the Web Forms template, it includes a master page with a Bootstrap navbar, as shown in figure 20-5. As you can see, this navbar looks different depending on whether the user is logged in. If the user isn’t logged in, the navbar displays links that let the user register or log in. If the user has already logged in and been authenticated, though, the navbar displays a link that includes the user’s name along with a link that lets the user log off.

To provide for these two views, the master page uses the LoginView and LoginStatus controls. You can see how this works in the aspx code that’s presented in this figure. Note that this code, like the code you’ll see in the next few figures, was generated automatically by the Web Forms template.

The LoginView control includes an AnonymousTemplate element and a LoggedInTemplate element. As their names imply, the AnonymousTemplate element is displayed to anonymous users, and the LoggedInTemplate element is displayed to authenticated users.

The AnonymousTemplate element shown here contains two <a> tags that link to the Register.aspx and Login.aspx pages in the Account directory. You’ll see both of these pages shortly. Also, notice that the URLs for these pages don’t include the .aspx file extension. That’s because, by default, the Web Forms template uses the FriendlyUrls feature you learned about in chapter 11.

In contrast, the LoggedInTemplate element contains more complex code. It starts with an <a> tag that displays the user’s name and links to the Manage.aspx page in the Account directory. Notice that this <a> tag uses declarative data binding with the <%# %> syntax to get the user’s name from the User object of the page’s HttpContext object. This data binding is similar to the data binding you saw in section 3 that uses the Eval method or the Item keyword.

The LoggedInTemplate also contains a LoginStatus control. This control can provide a link that lets authenticated users log off and a link that lets anonymous users log in. Since the control shown here is coded within a LoggedInTemplate element, though, it only provides a link for logging off.

The LogoutText property of the LoginStatus control specifies the text that’s used for the logout link. Then, the LogoutAction property indicates that the user should be redirected to another page on log off, and the LogoutPageUrl property indicates the page to be displayed. In this case, the user will be redirected to the default.aspx page in the root directory, since no page is named.

The LoginStatus control shown here also handles the LoggingOut event, which fires when the user logs off. The code in the code-behind file starts by getting the OwinContext object. Then, it uses the Authentication property to access the authentication functionality of that object, and it uses the SignOut method to log the user off. Notice that the argument for this method indicates the type of authentication that’s being used.

Although the LoginView and LoginStatus controls are included on the master page by default, you may occasionally want to add these controls to other pages. To do that, you can simply drag them from the Login group of the