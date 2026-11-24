```
<td onmouseover="Menu_HoverStatic(this)" onmouseout="Menu_Unhove(this)"
onkeyup="Menu_Key(this)" id="NavigationMenuUl">
<table>
<tr>
<td style="white-space:nowrap;">
<a class="NavigationMenu_1" href="About.aspx">About</a></td>
</tr>
</table>
</td>
```

As you can see it, is table-based output where most inline style information has been stripped off thanks to the IncludeStyleBlock property being set to false. Here's the markup you get according to the 4.0 rendering procedure:

```
<ul class="level1">
<li><a class="level1" href="Default.aspx">Home</a></li>
<li><a class="level1" href="About.aspx">About</a></li>
</ul>
```

The visual output is not the same as shown in Figure 6-1. To achieve a given visual result with the 3.5 rendering approach, you must add style information to the control declaration; in 4.0, you just edit at the CSS level.

![](bbox=[0.18, 0.5, 0.62, 0.54])

FIGURE 6-1 Menu rendering according to version 3.5 (left) and 4.0 (right).

In ASP.NET 4, a bunch of other controls feature additional properties to let developers gain more control over the structure of the returned markup. For example, some view controls (for example, FormView and Login) stop rendering inside of a table if you set the property RenderOuterTable to false. Likewise, validation controls and the Image control stop rendering inline style blocks. Finally, list controls such as the CheckBoxList control have additional options for the repeat layout to emit plain ordered or unordered HTML lists.

# Browser-Sensitive Rendering

In ASP.NET 4, as well as in older versions, you can declaratively assign a browser-specific value to a given control property. Here's a quick example:

```
<asp:Button ID="Button1" runat="server" Text="I'm a Button"
ie:Text="IE Button"
mozilla:Text="Firefox Button" />
```

The Text property of the button will contain "IE button" if the page is viewed through Internet Explorer and "Firefox button" if the page goes through Firefox. If another browser is