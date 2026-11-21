# Common CSS classes for working with check boxes and radio buttons

| Class | Description |
|---|---|
| checkbox | Provides default styling and padding for a check box element. |
| checkbox-inline | Makes a series of check box elements appear on the same line. |
| radio | Provides default styling and padding for a radio button element. |
| radio-inline | Makes a series of radio button elements appear on the same line. |
| disabled | Provides a “not allowed” cursor for the associated label. |

# CheckBox controls with default styling and a “not allowed” cursor

![](bbox=[0.15, 0.26, 0.31, 0.32])

```
```html
<div class="checkbox">
    <label><asp:CheckBox ID="chkOvernight" runat="server" Checked="True" />
    Overnight</label>
</div>
<div class="checkbox disabled">
    <label><asp:CheckBox ID="chkWrap" runat="server" Enabled="False" />
    Gift wrap</label>
</div>
```
```

# RadioButton controls styled to display inline

![](bbox=[0.15, 0.48, 0.43, 0.52])

```
```html
<label class="radio-inline">
    <asp:RadioButton ID="rdoGround" runat="server" GroupName="Shipping" />
    Ground</label>
<label class="radio-inline">
    <asp:RadioButton ID="rdo2Day" runat="server" GroupName="Shipping" />
    2nd Day</label>
<label class="radio-inline disabled">
    <asp:RadioButton ID="rdoOvernight" runat="server" GroupName="Shipping"
    Enabled="False" />Overnight</label>
```
```

# A CheckBoxList control with default styling

![](bbox=[0.15, 0.69, 0.31, 0.75])

```
```html
<asp:CheckBoxList ID="cblOptions" runat="server" CssClass="checkbox"
    RepeatLayout="UnorderedList">
    <asp:ListItem Selected="True">Overnight</asp:ListItem>
    <asp:ListItem Enabled="False">Gift wrap</asp:ListItem>
</asp:CheckBoxList>
```
```

# Description

+   - The Bootstrap classes for check boxes and radio buttons let you control the appearance of these items as well as the items in a check box or radio button list.
+   - It can be harder to style CheckBoxList and RadioButtonList controls with Bootstrap.