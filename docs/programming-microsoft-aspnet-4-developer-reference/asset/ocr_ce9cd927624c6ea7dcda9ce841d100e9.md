frame of the post can be programmatically adjusted using ad hoc HtmlForm properties—Method and Target.

# The HtmlForm Class

The HtmlForm class inherits from HtmlContainerControl, which provides the form with the capability of containing child controls. This capability is shared with other HTML control classes, such as HtmlTable, characterized by child elements and a closing tag.

# Properties of the HtmlForm Class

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