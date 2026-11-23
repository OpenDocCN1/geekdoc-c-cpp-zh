
![](img/70ec1e507fa16a933b9a183760a019c9_1214_0.png)

### FIGURE 40-2

> > Note that the ASP.NET Web Site template is not used here in order to keep things simple for the first example. The ASP.NET Web Site template includes techniques such as Master Pages, which you won't examine until the next chapter.

After a few moments, Visual Studio .NET should have set up the following:

- PCSWebSite1, a new solution containing the C# web site PCSWebSite1
- web.config, a configuration file for the web application

Next you need to add a web page. You can do this through the Website → Add New Item ... menu option. Select the Web Form template and leave the rest of the settings unchanged (with a file name of Default.aspx and the “Place code in separate file” option selected), and then click Add. This adds the following:

- Default.aspx, the first ASP.NET page in the web application
- Default.aspx.cs, a “code-behind” class file for Default.aspx

You can see all this in the Solution Explorer, as shown in Figure 40-3.

You can view .aspx files in design or source (HTML) view. This is the same as for Windows Forms (as discussed in Chapter 39, “Windows Forms”). The initial view in Visual Studio is either the design or source view for Default.aspx (you can toggle between the views or view them together in a split view using the buttons in the bottom left). The design view is shown in Figure 40-4.

![](img/70ec1e507fa16a933b9a183760a019c9_1214_1.png)

### FIGURE 40-3

![](img/70ec1e507fa16a933b9a183760a019c9_1214_2.png)

### FIGURE 40-4

Underneath the (currently empty) form, you can see where in the HTML for the form the cursor is currently positioned. Here the cursor is in a <div> element inside a <form> element inside the <body> element of the page. The <form> element is displayed as <form#form1> to identify the element by its id attribute, which you will see shortly. The <div> element is also labeled in the design view.

The source view for the page shows you the code generated inside the .aspx file:

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs"
    Inherits="_Default" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Untitled Page</title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
    </div>
    </form>
</body>
</html>
```

code snippet PCSWebSite1/Default.aspx

If you know any HTML syntax, then this will look familiar to you. You are presented with the basic code required for an HTML page following the XHTML schema, with a few extra bits of code. The most important extra is the <form> element, which has an id attribute of form1. This element will contain your ASP.NET code. The most important thing to note here is the runat attribute. Just as with the server-side code blocks you saw at the start of this section, this is set to server, meaning that the processing of the form will take place on the server. If you don't include this reference, then no server-side processing will be performed, and the form won't do anything. There can be only one server-side <form> element in an ASP.NET page.

The other interesting thing about this code is the <%# Page %> tag at the top. This tag defines page characteristics that are important to you as a C# web developer. There is a language attribute that specifies that you will use C# throughout your page, as you saw earlier with <script> blocks. (The default for ASP.NET pages is Visual Basic .NET, although this can be changed using a Web.config file, which you will see later in this chapter.) The other three attributes — AutoEventWireup, CodeFile, and Inherits — are used to associate the Web Form with a class in a code-behind code file, in this case the partial class _Default in the file Default.aspx.cs. This leads straight into a necessary discussion about the ASP.NET code model.

## The ASP.NET Code Model

In ASP.NET, a combination of layout (HTML) code, ASP.NET controls, and C# code is used to generate the HTML that users see. The layout and ASP.NET code are stored in an .aspx file, such as the one you looked at in the preceding section. The C# code that you add to customize the behavior of the form is contained either in the .aspx file or, as in the preceding example, in a separate .aspx.cs file, which is usually referred to as the “code-behind” file.

In a web site project, when an ASP.NET Web Form is processed — typically when a user requests the page, although sites can be precompiled — several things happen:

- The ASP.NET process examines the page and determines what objects must be created to instantiate the page object model.
- A base class for the page is dynamically created, including members for the controls on the page as well as event handlers for these controls (such as button click events).
- Additional code contained in the .aspx page is combined with this base class to complete the object model.
- The complete code is compiled and cached ready to process subsequent requests.
- HTML is generated and returned to the user.

In web applications the process is similar, although no dynamic compilation is required as web applications are precompiled by definition.

The code-behind file generated for you in the PCSWebSite1 web site for Default.aspx is initially very sparse. First, you see the default set of namespaces references that you are likely to use in ASP.NET web pages:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
```

Below these references, you see an almost completely empty partial class definition for Default.aspx:

```
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
    }
}
```

Here, the Page_Load() event handler can be used to add any code that is required when the page is loaded. As you add more event handlers, and so on, this class file will become increasingly full of code. Note that you don’t see the code that wires up this event handler to the page — event handlers are inferred by the ASP.NET runtime, as noted earlier. This is due to the AutoEventWireUp attribute — setting this to false will mean that you will need to associate the event handlers in your code with events on your own.

This class is a partial class definition because the process outlined earlier requires it. When the page is precompiled, a separate partial class definition is created from the ASP.NET code for your page. This includes all the controls you have added to the page. At design time, the compiler infers this partial class definition, which allows you to use IntelliSense in your code-behind to reference controls on your page.

## ASP.NET Server Controls

Your generated code doesn’t do very much yet, so next you need to add some content. You can do this in Visual Studio using the Web Form designer, which supports drag-and-drop in just the same way as the Windows Forms designer.

You can add three types of server controls to your ASP.NET pages:

- HTML server controls — These controls mimic HTML elements, which will be familiar to HTML developers.
- Web server controls — This is a new set of controls, some of which have the same functionality as HTML controls. These controls have a common naming scheme for properties and other elements to ease development, and provide consistency with analogous Windows Forms controls. There are also some completely new and very powerful controls, as you will see later. Several types of web server controls exist, including the standard ones such as buttons, validation controls for validating user input, login controls to simplify user management, and more complicated controls for dealing with data sources.
- Custom and user controls — These controls are defined by the developer and can be created in a number of ways, as discussed in Chapter 41.
