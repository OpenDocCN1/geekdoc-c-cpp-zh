**NOTE**
Form-processing scripts are oversimplified here for the sake of explanation within the scope of this book. The exact appearance (or name) of the variables made available to your processing script depends on the programming language of that script. But conceptually, it's valid to say that the name of the input element becomes the name of the variable and the value of the input element becomes that variable's value on the back-end.

check boxes, which are discussed later in this chapter). When the form is processed by a back-end script, each data item is identified by name. This name becomes a variable, which is filled with a value. The value is either what the user typed in the form or the value associated with the element the user selected.

For example, if a user enters Jane Doe in the text box defined previously, a variable is sent to the form processing script; the variable is user_name and the value of the variable is Jane Doe. Form-processing scripts work with these types of variable names and values.

To use this (or other) text fields in JavaScript, remember that the text object uses the name attribute; you would refer to the value of the field in the previous snippet as:

```
document.formname.user_name.value
```

Additional examples of name/value pairs are covered throughout this chapter.

# Including Hidden Data in Forms

Want to send certain data items to the server script that processes a form but don't want the user to see those data items? Use an `<input />` tag with a type="hidden" attribute. This attribute has no effect on the display; it just adds any name and value you specify to the form results when they are submitted.

If you are using a form-processing script provided by your web-hosting provider, you might use this attribute to tell a script where to email the form results. For example, including the following code will email the results to me@mysite.com after the form has been submitted:

```
<input type="hidden" name="mailto" value="me@mysite.com" />
```

You might sometimes see scripts using hidden input elements to carry additional data that might be useful when you receive the results of the form submission; some examples of hidden form fields include an email address and a subject for the email. If you are using a script provided by your web hosting provider, consult the documentation provided with that script for additional details about potential required hidden fields.