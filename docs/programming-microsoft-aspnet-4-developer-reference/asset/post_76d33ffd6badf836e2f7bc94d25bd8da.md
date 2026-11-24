
Such tools have recording features, and they keep track of user actions as they are performed and store them as a reusable script to play back. Some tools also offer you the ability to edit test scripts or write them from scratch. Here's a sample test program written for one of the most popular of these front-end test tools—WatiN. The program tests the sample page we discussed earlier with a drop-down list and a grid

```
public class SampleViewTests
{
    private Process webServer;

    [TestInitialize]
    public void TestSetup()
    {
        webServer = new Process();
        webServer.StartInfo.FileName = "WebDev.WebServer.exe";
        string path = ...;
        webServer.StartInfo.Arguments = String.Format(
            "/port:8080 /path: {0}", path);

        webServer.Start();
    }

    [TestMethod]
    public void CheckIfNicknamesNotUsed()
    {
        using (IE ie = new IE("http://localhost:8080/Samples/Datagrid"))
        {
            // Select a particular customer ID
            ie.SelectList("ddCustomerList").Option("1").Select();

            // Check the resulting HTML on first row, second cell
            Assert.AreEqual(
                "A Bike Store",
                ie.Table(Find.ById("gridOrders")).TableRow[0].TableCells[1].InnerHtml);
        }
    }

    [TestCleanup]
    public void TearDown()
    {
        webServer.Kill();
    }
}
```

The testing tool triggers the local Web server and points it to the page of choice. Next, it simulates some user actions and checks the resulting HTML.

Different tools might support a different syntax and might integrate with different environments and in different ways. However, the previous example gives you the gist of what it means to test the front end.

Web UI testing tools can be integrated as extensions into browsers (for example, Firefox), but they also offer an API for you to write test applications in C# or test harnesses using MSTest, NUnit, or other test frameworks. Table 8-7 lists a few popular tools.

| Tools | More information |
| :--- | :--- |
| ArtOfTest | http://www.artoffest.com/home.aspx |
| Selenium | http://seleniumhq.org |
| Visual Studio 2010 Coded UI Tests | http://msdn.microsoft.com/en-us/library/dd286726.aspx |
| WatiN | http://watin.sourceforge.net |

## Testing Posted Data

In ASP.NET MVC, testing the actual behavior of code-behind classes is relatively easy if you refactor the code to take that code out to a controller or a presenter. However, each method you test is expected to receive a bunch of parameters, either through the signature or via ASP.NET intrinsic objects.

How can you test that the browser really passes in correct data? In other words, how can you test posted data.

Sending automated POST requests to a URL is a feature that all the tools in Table 8-7 support. They all let you fill in and post a form. However, in that case, at least, the local Web server must be up and running. Posting to test pages that do nothing but return a Boolean answer (expected/unexpected) is a possible way to speed up things.

If you want to simply look at what is being transmitted, you can turn your attention to tools such as Fiddler (http://www.fiddler2.com/fiddler2) or HttpWatch (http://www.httpwatch.com).

> ASP.NET Web Forms was not designed with testability in mind. You can still test Web pages but at the cost of spinning up the entire ASP.NET runtime; or, more likely, you will reduce your efforts to just testing what’s strictly necessary at the code-behind level. The tools in Table 8-7 address, instead, the need to test the client user interface and simulate user actions that result in posted data.

## Summary

A Web page is a special type of a standalone component that has the additional tricky requirement of being able to work with the rest of the site. Amazingly, this generates a bunch of extra work because developers, architects, and designers must cooperate to produce a common and appealing look and feel, ease of maintenance, consistent rendering, navigation capabilities, and personalization capabilities. All around, there is room for a new professional with ad hoc and somewhat unique skills, such as Web testers and SEO and usability experts.

A successful Web site results from a usable composition of pages, which in turn result from a consistent composition of UI blocks. In this chapter, we first reviewed the technologies for page composition that you find available in ASP.NET (primarily, master pages), and then we moved toward other side topics, such as cross-browser rendering, search-engine optimization navigation, and UI testing.

In the next chapter, we'll complete the basics of the Web page by looking at input forms.

## Chapter 9

## ASP.NET Input Forms

> It’s not enough that we do our best; sometimes we have to do what’s required.
> —Winston Churchill

Although formless pages are still accepted and correctly handled, the typical ASP.NET Web Forms page contains a single `<form>` tag decorated with the `runat` attribute set to `server`. During server-side processing, such a `<form>` tag is mapped to an instance of the `HtmlForm` class. The `HtmlForm` class acts as the outermost container of all server controls and wraps them in a plain HTML `<form>` element when the page is rendered. The resulting HTML form posts to the same page URL. By design, it doesn’t give you any chance to set the action URL programmatically, and for this reason it is often said to be reentrant. The default method used to submit form data is POST, but GET can be used as well.

In most cases, the server form is the outermost tag of the page and is contained directly in `<body>`. In general, though, the server `<form>` tag can be the child of any other server container control, such as `<table>`, `<div>`, `<body>`, and other HTML generic control. (I covered HTML controls and Web controls in Chapter 6, “ASP.NET Core Server Controls.”) If any noncontainer server controls (for example, a `TextBox`) are placed outside the form tag, an exception is thrown as the page executes—no check is made at compile time. The exception is raised by the control itself when the host page begins to render. Noncontainer Web controls, in fact, check whether they are being rendered within the boundaries of a server form and throw an `HttpException` if they are not. A call to the `Page`’s `VerifyRenderingInServerForm` method does the job. (Be aware of this virtuous behavior when you get to writing custom controls.)

In this chapter, we’ll examine some aspects of form-based programming in ASP.NET, including how to use multiple forms in the same page and post data to a different page. We’ll also touch on input validation and validation controls.

## Programming with Forms

One of the most common snags Web developers face when they first approach the ASP.NET lifestyle is the fact that managed Web applications support the single-form interface model. In the single-form interface model, each page always posts to itself and doesn’t supply any hook for developers to set the final destination of the postback. What in HTML programming is the Action property of the form is simply not defined on the ASP.NET `HtmlForm` class. By default, each ASP.NET page can post only to itself, unless some specific API extensions are used to perform a cross-page post. Unlike the action URL, the HTTP method and the target frame of the post can be programmatically adjusted using ad hoc HtmlForm properties—Method and Target.

## The HtmlForm Class

The HtmlForm class inherits from HtmlContainerControl, which provides the form with the capability of containing child controls. This capability is shared with other HTML control classes, such as HtmlTable, characterized by child elements and a closing tag.

## Properties of the HtmlForm Class

The HtmlForm class provides programmatic access to the HTML <form> element on the server through the set of properties shown in Table 9-1. Note that the table includes only a few of the properties HtmlForm inherits from the root class Control.

**TABLE 9-1 Form Property**

| Property | Description |
|---|---|
| Attributes | Inherited from Control, gets a name/value collection with all the attributes declared on the tag. |
| ClientID | Inherited from Control, gets the value of UniqueID. |
| Controls | Inherited from Control, gets a collection object that represents the child controls of the form. |
| DefaultButton | String property, gets or sets the button control to display as the default button on the form. |
| DefaultFocus | String property, gets or sets the button control to give input focus when the form is displayed. |
| Disabled | Gets or sets a value indicating whether the form is disabled. It matches the disabled HTML attribute. |
| EncType | Gets or sets the encoding type. It matches the enctype HTML attribute. |
| ID | Inherited from Control, gets or sets the programmatic identifier of the form. The default value is aspnetForm. |
| InnerHtml | Inherited from HtmlContainerControl, gets or sets the markup content found between the opening and closing tags of the form. |
| InnerText | Inherited from HtmlContainerControl, gets or sets the text between the opening and closing tags of the form. |
| Method | Gets or sets a value that indicates how a browser posts form data to the server. The default value is POST. It can be set to GET if needed. |
| Name | Gets the value of UniqueID. |
| Style | Gets a collection of all cascading style sheet (CSS) properties applied to the form. |
| SubmitDisabledControls | Indicates whether to force controls disabled on the client to submit their values, allowing them to preserve their values after the page posts back to the server. False by default. |
