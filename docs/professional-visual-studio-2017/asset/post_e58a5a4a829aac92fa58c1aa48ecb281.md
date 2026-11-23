
small number of predefined layouts and styles.

![](img/4b094f2fedf2a850ca45ab75a3c83389_547_0.png)

### FIGURE 16-33

> NOTE
> Because you have total control over the HTML markup, the Configure ListView dialog box does not even attempt to parse any existing markup. Instead, if you reopen the window, it simply shows the default layout settings.

## Data Helper Controls

The DataPager control is used to split the data that is displayed by a UI control into multiple pages, which is necessary when you work with large data sets. It natively supports paging via either a NumericPagerField object, which lets users select a page number, or a NextPreviousPagerField object, which lets users navigate to the next or previous page. As with the ListView control, you can also write your own custom HTML markup for paging by using the TemplatePagerField object.

Finally, the QueryExtender control, introduced in ASP.NET version 4.0, provides a way to filter data from an EntityDataSource or LinqDataSource in a declarative manner. It is particularly useful for searching scenarios.

## MASTER PAGES

A useful feature of web development in Visual Studio is the ability to create _master pages_ that define sections that can be customized. This enables you to define a single page design that contains the common elements that should be shared across your entire site, specify areas that can house individualized content, and inherit it for each of the pages on the site.

To add a master page to your Web Application project, use the Add New Item command from the website menu or from the context menu in the Solution Explorer. This displays the Add New Item dialog, as shown in Figure 16-34, which contains a large number of item templates that can be added to a web application. You'll notice that besides Web Forms (.aspx) pages and Web User Controls, you can also add plain HTML files, style sheets, and other web-related file types. To add a master page, select the Master Page template, choose a name for the file, and click Add.

![](img/4b094f2fedf2a850ca45ab75a3c83389_549_0.png)

### FIGURE 16-34

When a master page is added to your website, it starts out as a minimal web page template with two empty ContentPlaceHolder components — one in the body of the web page and one in the head. This is where the detail information can be placed for each individual page. You can create the master page as you would any other web form page, complete with ASP.NET and HTML elements, CSSs, and theming.

If your design requires additional areas for detail information, you can either drag a new ContentPlaceHolder control from the Toolbox onto the page, or switch to Source view and add the following tags where you need the additional area:

```
<asp:ContentPlaceHolder id="aUniqueid" runat="server">
</asp:ContentPlaceHolder>
```

After the design of your master page has been finalized, you can use it for the detail pages for new web forms in your project. Unfortunately, the process to add a form that uses a master page is slightly different depending on whether you use a Web Application or a Web Site project. For a Web Application project, rather than adding a new Web Form, you should add a new Web Form using Master Page. This displays the Select a Master Page dialog box, as shown in Figure 16-35. In a Web Site project, the Add New Item window contains a check box titled Select Master Page. If you check this, the Select a Master Page dialog displays.

![](img/4b094f2fedf2a850ca45ab75a3c83389_550_0.png)

### FIGURE 16-35

Select the master page to be applied to the detail page, and click OK. The new web form page that is added to the project includes one or more Content controls, which map to the ContentPlaceHolder controls on the master page.

It doesn't take long to see the benefits of master pages and understand why they have become a popular feature. However, it is even more useful to create nested master pages.

Working with nested master pages is not much different from working with normal master pages. To add one, select Nested Master Page from the Add New Item window. You are prompted to select the parent master page via the Select a Master Page window (refer to Figure 16-35). When you subsequently add a new content web page, any nested master pages are also shown in the Select a Master Page window.

## RICH CLIENT-SIDE DEVELOPMENT

In the past couple of years the software industry has seen a fundamental shift toward emphasizing the importance of the end user experience in application development. Nowhere has that been more apparent than in the development of web applications. Fueled by technologies such as AJAX and an increased appreciation of JavaScript, you are expected to provide web applications that approach the richness of their desktop equivalents.

Microsoft has certainly recognized this and includes a range of tools and functionality in Visual Studio 2017 that support the creation of rich client-side interactions. There is integrated debugging and IntelliSense support for JavaScript and ASP.NET AJAX is shipped with Visual Studio 2017. These tools make it much easier for you to design, build, and debug client-side code that provides a much richer user experience.

## Developing with JavaScript

Writing JavaScript client code has long had a reputation for being difficult, even though the language is quite simple. Because JavaScript is a dynamic, loosely typed programming language — different from the strong typing enforced by Visual Basic and C# — JavaScript’s reputation is even worse in some .NET developer circles. Thus, one of the most useful features of Visual Studio for web developers is IntelliSense support for JavaScript. The IntelliSense begins immediately as you start typing, with prompts for native JavaScript functions and keywords such as var, alert, and eval. Furthermore, the JavaScript IntelliSense in Visual Studio 2017 automatically evaluates and infers variable types to provide more accurate IntelliSense prompts. For example, in Figure 16-36 you can see that IntelliSense has determined that optSelected is an HTML object because a call to the document.getElementById function returns that type.

```
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<title>IntelliSense Test Page</title>
<script type="text/javascript">
function showOptions() {
    var optSelected = document.getElementById("myElementId");
    optSelected.ha
</script>
</head>
<body>
<form id="form1" runat="server">
```

### FIGURE 16-36

In addition to displaying IntelliSense within web forms, Visual Studio supports IntelliSense in external JavaScript files. It also provides IntelliSense help for referenced script files and libraries, such as the Microsoft AJAX library.

Microsoft has extended the XML commenting system in Visual Studio to recognize comments on JavaScript functions. IntelliSense detects these XML code comments and displays the summary, parameters, and return type information for the function.

Although Visual Studio constantly monitors changes to files in the project and updates the IntelliSense as they happen, a couple of limitations could prevent the JavaScript IntelliSense from displaying information in certain circumstances, including:

- A syntax or other error in an external referenced script file.
- Invoking a browser-specific function or object. Most web browsers provide a set of objects that is proprietary to that browser. You can still use these objects, and many popular JavaScript frameworks do; however, you won't get IntelliSense support for them.
- Referencing files outside the current project.

One feature of ASP.NET that is a boon to JavaScript developers is the ClientIDMode property that is available for web server controls. In earlier versions, the value that was generated for the id attribute on generated HTML controls made it difficult to reference these controls in JavaScript. The ClientIDMode property fixes this by defining two
