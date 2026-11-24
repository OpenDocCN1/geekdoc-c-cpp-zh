# Managing Meta Information

The HtmlMeta control is a helper object to allow programmatic control over the HTML <meta> element. Located within the <head> section, a <meta> tag contains some meta information about the rendered page. A <meta> element is characterized by a name and an associated value. You use Name property to specify the metadata property name, and the Content property to specify the associated value:

```
// Meta information providing some clue to search engines
var meta1 = new HtmlMeta
{
    Name = "keywords",
    Content = "Key terms that describe your page"
};
Page.Header.Controls.Add(meta1);
```

You can use the Scheme property to define some content for the scheme attribute of the HTML <meta> tag to provide additional information to user agents on how to interpret the meta information.

Finally, you use the HttpEquiv property instead of Name when you need to assign a value to the http-equiv attribute of the resulting HTML <meta> element.

Important If your <head> section contains code blocks, you are not allowed to enter changes to its structure, such as adding new controls for <meta> and <link> tags. If you do so, you'll get a run-time exception. A common reason to have code blocks in a server-side <head> tag is to resolve script URLs. Here's a common example:

```
<head runat="server">
<script src="<%= ResolveUrl("~/Scripts/jquery-1.4.2.min.js") %>"
        type="text/javascript"></script>
</head>
```

This code just prevents you from programmatically adding new controls to the Header object. The workaround simply consists of moving the script tag away from the <head> block. A good place to move it could be the bottom of the page, which also would deliver better rendering performance for the page. The browser usually stops rendering when it encounters a <script> tag and resumes after the script is downloaded. By placing all the <script> tags at the bottom of the body, your page starts doing some graphic work sooner (at least if it is linked to large script files).

# Navigating to a URL

The HtmlAnchor class is the programmatic way of accessing and configuring the <a> tag. With respect to the other container controls, the HtmlAnchor class provides a few extra properties, such as HRef, Name, Target, and Title. The HRef property sets the target of the hyperlink and can be used to navigate to the specified location. The Name property names a