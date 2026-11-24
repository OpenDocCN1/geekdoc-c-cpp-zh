shown will be overridable by the developer; if the theme is a customization theme, those settings determine the final look and feel of the control. Properties that the theme leaves blank are set according to the control's defaults or the .aspx source.

> **Important** Whatever theme you apply—customization or style sheet—control properties can always be modified through code in page events such as Init and Load.

A theme can contain multiple skins for a given control, each identified with a unique name—the SkinID attribute. When the SkinID attribute is set, the skin is said to be a named skin. A theme can contain any number of named skins per control, but just one unnamed (default) skin. You select the skin for a control in an ASP.NET themed page by setting the control's SkinID property. The value of the control's SkinID property should match an existing skin in the current theme. If the page theme doesn't include a skin that matches the property, the default skin for that control type is used. The following code shows two named skins for a button within the same theme:

```
<!-- Place these two definitions in the same .skin file -->
<asp:button skinid="SkinClassic" BackColor="gray" />
<asp:button skinid="SkinTrendy" BackColor="Lightcyan" />
```

When you enable theming on a page, by default all controls in that page will be themed except controls and individual control properties that explicitly disable theming.

# Taking Control of Theming

The ASP.NET theming infrastructure provides the EnableTheming Boolean property to disable skins for a control and all its children. You can configure a page or control to ignore themes by setting the EnableTheming property to false. The default value of the property is true. EnableTheming is defined on the Control class and inherited by all server controls and pages. If you want to disable theme support for all controls in a page, you can set the EnableTheming attribute on the @Page directive.

> **Important** Note that the EnableTheming property can be set only in the Page_PreInit event for static controls—that is, controls defined in the .aspx source. For dynamic controls—that is, controls created programmatically—you must have set the property before adding the control to the page's control tree. A control is added to the page's control tree when you add to the Controls collection of the parent control—typically, the form or another control in the form.

When is disabling themes useful? Themes are great at ensuring that all page controls have a consistent look and feel, but at the same time themes override the visual attributes of any control for which a skin is defined. You can control the overriding mechanism a bit by switching style sheet and customization themes. However, when you want a control or page to maintain its predefined look, you just disable themes for that page or control.