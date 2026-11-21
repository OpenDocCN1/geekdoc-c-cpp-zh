# How to use the common server controls

The topics that follow show you how to use some of the common server controls. For the most part, it's just a matter of dragging a control onto a form and using the Properties window to set the Appearance and Behavior properties that make the control work the way you want it to. You can also work with these properties directly in the aspx code if you prefer.

# How to use labels and text boxes

Figure 6-4 presents the properties that you need for working with labels and text boxes. For both of these controls, the Text property specifies the text that's stored in the control.

For a label, the AssociatedControlID property specifies the control that the label identifies. Although you don't need to set this property for all controls, you do need to set it when you provide an access key for a label, as shown in the last figure. Also, setting this property improves your website's user accessibility by allowing an assistive device for a visually-impaired user to say what control the label is for. Note that this property is converted to a for attribute in the HTML for the label.

For a text box, the TextMode property determines whether the box can accept and display one or more lines of text (SingleLine or MultiLine). Then, for a multiline text box, you can use the Rows property to specify the number of lines that are shown in the text box and the Wrap property to specify whether the lines are automatically wrapped when they exceed the width of the box.

For both single and multiline text boxes, you can use the MaxLength property to specify the maximum number of characters that the user can enter into the box. You can also use the Columns property to specify the width of the box in characters. Although you can also use CSS to set the appearance of a text box, including its width, please note that ASP.NET generates an HTML textarea element for a multiline text box, not an input element.

For a SingleLine control (the default), the TextMode property can be used to specify the HTML type attribute for the input element that's generated for the control. If, for example, you set the TextMode property to Password, the characters that the user enters are masked so they can't be read.

Beyond that, the TextMode property can be used to specify values like those listed in this figure that are converted to the HTML5 type attributes. For instance, the TextMode property can be set to “Email” if the text box is supposed to get an email address, and it can be set to “Phone” if the text box is supposed to get a telephone number. For semantic reasons, it’s good to set these HTML5 attributes because they indicate what type of data each control is for.

At present, though, support for the HTML5 type attributes varies from one browser to another. At this writing, for example, Firefox, Chrome, Internet Explorer, and Opera support the Email type by providing automatic data validation for the entry in the text box, but Safari treats an Email text box just like any other text box. Similarly, Chrome and Opera fully support the Date