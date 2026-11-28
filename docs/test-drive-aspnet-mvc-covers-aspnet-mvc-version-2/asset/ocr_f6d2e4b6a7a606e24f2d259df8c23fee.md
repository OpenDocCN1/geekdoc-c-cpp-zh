# Stubbing + Web Services = Fewer Headaches

Another effective use of a mocking framework is to create stubs for web services that you talk to. It removes the need to have those services available when you're developing on your local machine. To do so, simply register a stub with Castle Windsor instead of the class that makes a network call to the real web service.

To verify that all this occurred, we simply check the response URL for the presence of google and check that our parameter is there. Let's get this test green:

```
Download WebServices/BloggerGateway.cs

public class BloggerGateway
{
    const string ipAddressOfSite = "10.1.10.12";
    const long blogId = 2580952471083668495;

    public string AuthenticateURL(string todoTitle)
    {
        return string.Format(
            "https://www.google.com/accounts/AuthSubRequest" +
            "?next=http://[0]/Todo/BloggerAuthorized?title=[1]" +
            "&scope=http://www.blogger.com/feeds/[2]/posts/default"
            , ipAddressOfSite, todoTitle, blogId);
    }
}
```

We'll use my blog as a test case.4 Let's hard-code both the ipAddress of our site as well as the unique identifier for the blog we want to modify. We also pass in the title of the Todo. Google requires that two parameters be passed to its service for authorization. The first is next, which instructs Google to redirect to our site's URL on successful authorization. In this case, we're setting this to the ipAddress of our computer. Next is the scope parameter, which specifies the URL of the Google service from which we are requesting information. Here we want to put in the unique blog address that we want to access.

Again, since authentication requires human interaction, we cannot automate beyond this without registering our site with Google. So for