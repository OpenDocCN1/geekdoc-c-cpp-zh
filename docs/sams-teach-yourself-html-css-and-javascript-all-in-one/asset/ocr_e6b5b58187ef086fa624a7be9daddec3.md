# # Submitting Form Data

Forms typically include a button that submits the form data to a script on the server or invokes a JavaScript action. You can put any label you like on the submit button with the value attribute:

```
<input type="submit" value="Place My Order Now!" />
```

A gray button will be sized to fit the label you put in the value attribute. When the user clicks it, all data items on the form are sent to the email address or script specified in the form's action attribute.

You can also include a Reset button that clears all entries on the form so users can start over if they change their minds or make mistakes. Use the following:

```
<input type="reset" value="Clear This Form and Start Over" />
```

If the standard Submit and Reset buttons look a little bland to you, remember that you can style them using CSS. If that's not good enough, you'll be glad to know that there is an easy way to substitute your own graphics for these buttons. To use an image of your choice for a Submit button, use the following:

```
<input type="image" src="button.gif" alt="Order Now!" />
```

The button.gif image will display on the page and the form will be submitted when a user clicks the button.gif image. You can also include any attributes normally used with the <img /> tag, such as alt and style.

The form element also includes a generic button type. When using type="button" in the <input /> tag, you will get a button that performs no action on its own but can have an action assigned to it using a JavaScript event handler.

# ## Using JavaScript for Form Events

The form object has two methods: submit() and reset(). You can use these methods to submit the data or reset the form yourself, without requiring the user to press a button. One reason for this is to submit the form when the user clicks an image or performs another action that would not usually submit the form.

The form object has two event handlers, onSubmit and onReset. You can specify a group of JavaScript statements or a function call for these events within the <form> tag that defines the form.

> > **CAUTION**
> > If you use the submit() method to send data to a server or by email, most browsers will prompt the user to verify that he wants to submit the information. There's no way to do this behind the user's back.