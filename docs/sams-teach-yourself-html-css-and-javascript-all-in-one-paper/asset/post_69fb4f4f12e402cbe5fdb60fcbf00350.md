
pressed, and the pop-up window shows the results.

## FIGURE 26.2

![](img/3870a92c21cd6c467f898ec70773caaf_538_0.png)

Displaying data from a form in a pop-up window.

## Sending Form Results by Email

One easy way to use a form is to send the results by email. You can do this without using any JavaScript, although you could use JavaScript to validate the information entered (as you'll learn later in this chapter).

To send a form's results by email, you use the mailto: action in the form's action attribute. Listing 26.3 is a modified version of the name and address form from Listing 26.2 that sends the results by email.

### LISTING 26.3 Sending a Form's Results by Email

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Form Submit Example</title>
</head>
<body>
<h1>Form Submit Example</h1>
<p>Enter the following information. When you press the Send button, the data you entered will be send via e-mail.</p>
<form name="form1" method="post" action="mailto:user@Domain.com" enctype="text/plain">
```

### LISTING 26.3 Continued

```xml
<p>NAME: <input type="text" name="name" size="50" /></p>
<p>ADDRESS: <input type="text" name="address" size="50" /></p>
<p>PHONE: <input type="text" name="phone" size="50" /></p>
<p><input type="submit" value="Submit Form" /></p>
</form>
</body>
</html>
```

To use this form, change user@domain.com in the action attribute of the <form> tag to your email address. Notice the enctype="text/plain" attribute in the <form> tag. This ensures that the information in the email message will be in a readable plain-text format rather than encoded.

Although this provides a quick and dirty way of retrieving data from a form, the disadvantage of this technique is that it is highly browser dependent. Whether it will work for each user of your page depends on the configuration of her browser and email client.

### CAUTION

Because this technique does not consistently work on all browsers, I don't recommend you use it. Some browsers will ignore your mail client; others will send the form data via your browser-based email account. This example is offered more as an example of a process you could use JavaScript to accomplish and might see in many scripts you find on the web. For a more reliable way of sending form results, you can use a server-side form-to-email script; your hosting provider will likely have one or more available for your use.

### TRY IT YOURSELF

### Validating a Form

One of JavaScript's most useful purposes is validating forms. This means using a script to verify that the information entered is valid—for example, that no fields are blank and that the data is in the right format.

You can use JavaScript to validate a form whether it's submitted by email or to a server-side script or is simply used by a script. Listing 26.4 is a version of the name and address form that includes validation.

### LISTING 26.4 A Form with a Validation Script

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Form Submit Example</title>
<script type="text/javascript">
function validate() {
if (document.form.name.value.length < 1) {
alert("Please enter your full name.");
return false;
}
if (document.form.address.value.length < 3) {
alert("Please enter your address.");
return false;
}
```

### TRY IT YOURSELF

### Validating a Form continued

### NOTE

The validation in this script is basic—you could go further and ensure that the phone field contains only numbers and the right amount of digits by using JavaScript's string features described in Chapter 16, "Using JavaScript Arrays, Strings, and Arrays."

### TIP

You can also use the onchange event handler in each form field to call a validation routine. This allows the field to be validated before the Submit button is pressed.

### LISTING 26.4 Continued

```xml
if (document.form1.phone.value.length < 3) {
 alert("Please enter your phone number.");
 return false;
 }
 return true;
}
</script>
</head>
<body>
<h1>Form Submit Example</h1>
<p>Enter the following information. When you press the Send button, the data you entered will be send via e-mail.</p>
<form name="form1" method="post" action="mailto:user@domain.com"
 enctype="text/plain" onsubmit="return validate();">
<p>NAME: <input type="text" name="name" size="50" /></p>
<p>ADDRESS: <input type="text" name="address" size="50" /></p>
<p>PHONE: <input type="text" name="phone" size="50" /></p>
<p><input type="submit" value="Submit Form" /></p>
</form>
</body>
</html>
```

This form uses a function called validate() to check the data in each of the form fields. Each if statement in this function checks a field's length. If the field is long enough to be valid, the form can be submitted; otherwise, the submission is stopped and an alert message is displayed.

This form is set up to send its results by email, as in Listing 26.3. If you want to use this feature, be sure to read the information about email forms earlier in this chapter and change user@domain.com to your desired email address.

The <form> tag uses an onsubmit event handler to call the validate() function. The return keyword ensures that the value returned by validate() will determine whether the form is submitted.

Figure 26.3 shows this script in action. The form has been filled out except for the name, and a dialog box indicates that the name needs to be entered.

### TRY IT YOURSELF

### Validating a Form continued

### FIGURE 26.3

![](img/3870a92c21cd6c467f898ec70773caaf_541_0.png)

## Summary

This chapter demonstrated how to create HTML forms, which allow your visitors to provide information to you.

You learned about all the major form elements and how form-processing scripts interpret the names and value attributes of those elements. When you are ready to try a back-end form processing script, you're now well-versed in the front-end details.

You also learned how form elements can be used with JavaScript. You learned about the form object and the objects for the various form elements and used them in several sample scripts.

We stopped short of doing anything in-depth with that information because form handling requires an external script to process that form. You did learn one way to send simple form data by email and how to use JavaScript to validate a form before it is submitted.

Table 26.1 summarizes the HTML tags and attributes covered in this chapter.

## TABLE 26.1 HTML Tags and Attributes Covered in Chapter 26

| Tag/Attribute | Function |
| :--- | :--- |
| `<form>... </form>` | Indicates an input form. |
| **Attributes** | |
| `action="scripturl"` | The address of the script to process this form input. |
| `method="post"/"get"` | How the form input will be sent to the server. Normally set to post, rather than get. |
| `<input />` | An input element for a form. |
| **Attributes** | |
| `type="controltype"` | The type for this input widget. Possible values are check-box, hidden, radio, reset, submit, text, and image. |
| `name="name"` | The unique name of this item, as passed to the script. |
| `value="value"*` | The default value for a text or hidden item. For a check box or radio button, it's the value to be submitted with the form. For reset or submit buttons, it's the label for the button itself. |
| `src="imageurl"` | The source file for an image. |
| `checked="checked"` | For check boxes and radio buttons. Indicates that this item is checked. |
| `size="width"` | The width, in characters, of a text input region. |
| `maxlength="maxlength"` | The maximum number of characters that can be entered into a text region. |
| `<textarea>... </textarea>` | Indicates a multiline text entry form element. Default text can be included. |
| **Attributes** | |
| `name="name"` | The name to be passed to the script. |
| `rows="numrows"` | The number of rows this text area displays. |
| `cols="numchars"` | The number of columns (characters) this text area displays. |
| `<select>... </select>` | Creates a menu or scrolling list of possible items. |
| **Attributes** | |
| `name="name"` | The name that is passed to the script. |
| `size="numelements"` | The number of elements to display. If size is indicated, the selection becomes a scrolling list. If no size is given, the selection is a drop-down pick list. |
| `multiple="multiple"*` | Allows multiple selections from the list. |
| `<option>... </option>` | Indicates a possible item within a `<select>` element. |
| **Attributes** | |
| `selected="selected"*` | With this attribute included, the `<option>` will be selected by default in the list. |
| `value="value"` | The value to submit if this `<option>` is selected when the form is submitted.
