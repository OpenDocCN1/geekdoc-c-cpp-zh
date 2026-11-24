client to consume. The control lets you specify a document to work with and, optionally, a transformation to apply. The XML document can be specified in a variety of formats—an XML document object model, string, or file name. The XSLT transformation can be defined through either an already configured instance of the .NET Framework XslTransform class or a file name.

```
<asp:xml runat="server"
documentsource="document.xml"
transformsource="transform.xsl" />
```

If you're going to apply some transformation to the XML data, you can also embed it inline between the opening and closing tags of the control. The control also makes it easier to accomplish a common task: apply browser-dependent transformations to portions of the page expressed in an XML meta language. In this case, you exploit the programming interface of the control as follows:

```
<asp:xml runat="server" id="theXml" documentsource="document.xml" />
```

In the Page_Load event, you just check the browser capabilities and decide which transformation should be applied:

```
void Page_Load(object sender, EventArgs e)
{
 if (IsInternetExplorer(Request.Browser))
 theXml.TransformSource = "ie5.xsl";
 else
 theXml.TransformSource = "downlevel.xsl";
}
```

# The PlaceHolder Control

The PlaceHolder control is one of the few controls in the WebControls namespace that isn't derived from the WebControl class. It inherits from Control and is used only as a container for other controls in the page. The PlaceHolder control does not produce visible output of its own and is limited to containing child controls dynamically added through the Controls collection. The following code shows how to embed a placeholder control in a Web page:

```
<asp:placeholder runat="server" id="theToolbar" />
```

After you have a placeholder, you can add controls to it. As mentioned, the placeholder does not add extra functionality, but it provides for grouping and easy and direct identification of a group of related controls. The following code demonstrates how to create a new button and add it to an existing placeholder:

```
Button btn = new Button();
btn.Text = "Click me";
theToolbar.Controls.Add(btn);
```