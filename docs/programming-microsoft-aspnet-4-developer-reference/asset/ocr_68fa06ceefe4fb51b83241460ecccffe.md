The client HTML form element fits into the ExtraContent placeholder.

All in all, nested HTML forms are a nonissue—you just don’t use them. However, a common pitfall in ASP.NET development is that because of master pages you inadvertently end up with nested forms in an attempt to add a second innocent client HTML form.

# Multiple Server <form> Tags on a Page

ASP.NET makes it quite clear: you just can’t have multiple server forms in the same Web page. Given the dynamics of page rendering, an exception is thrown if more than one HtmlForm control attempts to render. (See Figure 9-2.)

![](bbox=[0.18, 0.3, 0.6, 0.66])

FIGURE 9-2 Using multiple server forms in a page throws a rendering exception.

A little-known fact is that a Web form can actually contain as many server-side forms as needed as long as only one at a time is visible. For example, a page with, say, three <form runat=server> tags is allowed, but only one form can be actually rendered. By playing with the Visible property of the HtmlForm class, you can change the active server form during the page lifetime.