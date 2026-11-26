
## Text Fields and Text Areas

The `<input type="text">` attribute mentioned earlier this chapter allows the user to enter only a single line of text. When you want to allow multiple lines of text in a single input item, use the `<textarea>` and `</textarea>` tags to create a text area instead of just a text field. Any text you include between these two tags is displayed as the default entry. Here's an example:

```
<textarea name="comments" rows="4" cols="20">Your message here...</textarea>
```

As you probably guessed, the rows and cols attributes control the number of rows and columns of text that fit in the input box. The cols attribute is a little less exact than rows and approximates the number of characters that fit in a row of text. Text area boxes do have a scrollbar, however, so the user can enter more text than what fits in the display area.

The text and textarea objects also have a few methods you can use:

- focus() sets the focus to the field. This positions the cursor in the field and makes it the current field.
- blur() is the opposite; it removes the focus from the field.
- select() selects the text in the field, just as a user can do with the mouse. All of the text is selected; there is no way to select part of the text.

You can also use event handlers to detect when the value of a text field changes. The text and textarea objects support the following event handlers:

- The onfocus event happens when the text field gains focus.
- The onblur event happens when the text field loses focus.
- The onchange event happens when the user changes the text in the field and then moves out of it.
- The onselect event happens when the user selects some or all of the text in the field. Unfortunately, there's no way to tell exactly which part of the text was selected. (If the text is selected with the select() method described previously, this event is not triggered.)

If used, these event handlers should be included in the `<input>` tag declaration. For example, the following is a text field including an onchange event that displays an alert:

```
<input type="text" name="text1" onChange="window.alert('Changed.');" />
```

## Submitting Form Data

Forms typically include a button that submits the form data to a script on the server or invokes a JavaScript action. You can put any label you like on the submit button with the value attribute:

```
<input type="submit" value="Place My Order Now!" />
```

A gray button will be sized to fit the label you put in the value attribute. When the user clicks it, all data items on the form are sent to the email address or script specified in the form's action attribute.

You can also include a Reset button that clears all entries on the form so users can start over if they change their minds or make mistakes. Use the following:

```
<input type="reset" value="Clear This Form and Start Over!" />
```

If the standard Submit and Reset buttons look a little bland to you, remember that you can style them using CSS. If that's not good enough, you'll be glad to know that there is an easy way to substitute your own graphics for these buttons. To use an image of your choice as a Submit button, use the following:

```
<input type="image" src="button.gif" alt="Order Now!" />
```

The button.gif image will display on the page and the form will be submitted when a user clicks the button.gif image. You can also include any attributes normally used with the <img /> tag, such as alt and style.

The form element also includes a generic button type. When using type="button" in the <input /> tag, you will get a button that performs no action on its own but can have an action assigned to it using a JavaScript event handler.

### Using JavaScript for Form Events

The form object has two methods: submit() and reset(). You can use these methods to submit the data or reset the form yourself, without requiring the user to press a button. One reason for this is to submit the form when the user clicks an image or performs another action that would not usually submit the form.

The form object has two event handlers, onsubmit and onreset. You can specify a group of JavaScript statements or a function call for these events within the <form> tag that defines the form.

**CAUTION** If you use the submit() method to send data to a server or by email, most browsers will prompt the user to verify that he wants to submit the information. There's no way to do this behind the user's back.

If you specify a statement or a function for the onSubmit event, the statement is called before the data is submitted to the server-side script. You can prevent the submission from happening by returning a value of false from the onSubmit event handler. If the statement returns true, the data will be submitted. In the same fashion, you can prevent a Reset button from working with an onReset event handler.

## Accessing Form Elements with JavaScript

The most important property of the form object is the elements array, which contains an object for each of the form elements. You can refer to an element by its own name or by its index in the array. For example, the following two expressions both refer to the first element in the form shown in Listing 26.1:

```
document.gbForm.elements[0]
document.gbForm.name
```

If you do refer to forms and elements as arrays, you can use the length property to determine the number of objects in the array: document.forms.length is the number of forms in a document, and document.gbForm.elements.length is the number of elements in the gbForm form.

You can also access form elements using the W3C DOM. In this case, you use an id attribute on the form element in the HTML document, and use the document.getElementById() method to find the object for the form. For example, this statement finds the object for the text field called name and stores it in the name variable:

```
name = document.getElementById('name');
```

This enables you to quickly access a form element without first finding the form object. You can assign an id to the <form> tag and find the corresponding object if you need to work with the form’s properties and methods.

## Displaying Data from a Form

As a simple example of using forms, Listing 26.2 shows a form with name, address, and phone number fields, as well as a JavaScript function that displays the data from the form in a pop-up window.

### NOTE

Both forms and elements can be referred to by their own names or as indices in the forms and elements arrays. For clarity, the examples in this chapter use individual form and element names rather than array references. You’ll also find it easier to use names in your own scripts.

## LISTING 26.2 A Form That Displays Data in a Pop-up Window

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Form Display Example</title>
<script type="text/javascript">
function display() {
	var win = window.open("", "NewWin",
		"toolbar=no,width=300,height=200")
	message = "<ul><li><strong>NAME: </strong>" +
		document.form1.name.value;
	message += "<li><strong>ADDRESS: </strong>" +
		document.form1.address.value;
	message += "<li><strong>PHONE: </strong>" +
		document.form1.phone.value + "</ul>";
	win.document.write(message);
}
</script>
</head>
<body>
<h1>Form Display Example</h1>
<p>Enter the following information. When you press the Display
button, the data you entered will be displayed in a pop-up.</p>
<form name="form1" method="get" action="">
<p>NAME: <input type="text" name="name" size="50" /></p>
<p>ADDRESS: <input type="text" name="address" size="50" /></p>
<p>PHONE: <input type="text" name="phone" size="20" /></p>
<p><input type="button" value="Display" onclick="display();" /></p>
</form>
</body>
</html>
```

Here is a breakdown of how this HTML document and script work:

- The <script> section in the document's header defines a function called display() that opens a new window and displays the information from the form.
- The <form> tag begins the form. Because this form is handled entirely by JavaScript, the form action and method have no value.
- The <input /> tags define the form's three fields: your name, address, and phone. The last <input /> tag defines the Display button, which is set to run the display() function.

Figure 26.2 shows this form in action. The Display button has been
