# How to apply a customization theme

# To all pages of an application

```
<system.web>
    <pages theme="Bats"/></pages>
</system.web>
```

# To a single page at design time

```
<%@ Page Language="C#" Theme="Bats" %>
```

# To a single page at run time

```
protected void Page_PreInit(object sender, EventArgs e) {
    Page.Theme = Session["MyTheme"].ToString();
}
```

# How to apply a style sheet theme

# To all pages of an application

```
<system.web>
    <pages styleSheetTheme="Bats"/></pages>
</system.web>
```

# To a single page at design time

```
<%@ Page Language="C#" StyleSheetTheme="Bats" %>
```

# To a single page at run time

```
public override string StyleSheetTheme {
    get { return Session["MyTheme"].ToString(); }
    set { Session["MyTheme"] = value; }
}
```

# How to apply a skin to a control

# At design time

```
<asp:Label ID="lblMessage" runat="server" SkinID="Head1"/></asp:Label>
```

# At runtime

```
protected void Page_PreInit(object sender, EventArgs e) {
    lblName.SkinID = Session["MySkinID"].ToString();
}
```

# Description

+   • To apply a theme to all the pages of an application, you can edit the web.config file.
+   • To apply a theme to a single page at design time, you can use the Theme or StyleSheetTheme attribute of the Page directive.
+   • To apply a theme to a single page at runtime, you can use the Theme property or override the StyleSheetTheme property of the page.
+   • To apply a skin to a control, you can use the SkinID attribute or property of the control.
+   • You add runtime code for customization themes and skins to the event handler for the PreInit event of the page so the code is executed before the HTML elements and ASP.NET controls are added to the page.