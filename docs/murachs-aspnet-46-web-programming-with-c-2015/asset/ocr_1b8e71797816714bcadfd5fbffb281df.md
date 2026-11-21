# Common label properties

| Property | HTML | Description |
| :--- | :--- | :--- |
| AssociatedControlID | for | Associates a label with a control. Sometimes, this property is required, like when working with check boxes and radio buttons. |
| Text | | The text content of the label. |

# Common text box properties

| Property | Description |
| :--- | :--- |
| TextMode | The type of text box. SingleLine (the default) creates a standard text box, MultiLine creates a text box that has more than one line of text, and Password causes the characters that are entered to be masked. This property can also be used to generate the HTML5 type attribute for the input element that is rendered for a text box. |
| Text | The text content of the text box. |
| MaxLength | The maximum number of characters that can be entered into the text box. |
| Wrap | Determines whether or not text wraps automatically when it reaches the end of a line in a multiline text box. The default is True. |
| ReadOnly | Determines whether the user can change the text in the text box. The default is False, which means that the text can be changed. |
| Columns | The width of the text box in characters. The actual width is based on the font that's used for the entry. |
| Rows | The height of a multiline text box in lines. The default value is 0, which sets the height to a single line. |

# Common TextMode values for the HTML5 type attributes for input elements

+   Email Url Phone Number Range
+   Date Time Search Color

# The aspx for a label and a multiline text box

```
<label for="txtMessage">Please enter any special instructions</label>
<asp:TextBox ID="txtMessage" runat="server" Rows="5" TextMode="MultiLine">
</asp:TextBox>
```

# The aspx for a text box that gets an email address

```
<asp:TextBox ID="txtEmail" runat="server" TextMode="Email"></asp:TextBox>
```

# Description

+   - The HTML5 TextMode values get rendered as type attributes for input elements. For semantic reasons, it's good to use these attributes because they indicate what type of data each control is for.
+   - At present, the HTML5 type values are supported at varied levels by desktop and laptop browsers, but mobile devices provide better support. For instance, most mobile devices adjust the keyboard for the email, url, and tel types to make data entry easier.