We can also access the form controls using their name attributes as if it was a property of the form object. So, for example, the input field has a name attribute of searchInput and can be accessed using this code:

```
const input = form.searchInput
```

The square bracket notation can also be used instead (again, this is useful if there are any naming clashes with existing property and method names, or if the name is an invalid variable name):

```
const input = form['searchInput']
```

# Form Properties and Methods

Form objects have a number of useful properties and methods that can be used to interact with the form.

The form.submit() method will submit the form automatically. Note that submitting a form using this method won't trigger the form submit event that's covered in the next section.

A form can be submitted manually by the user employing a button or input element with a type attribute of submit, or even an input element with a type attribute of image:

```
<button type='submit'>Submit</button>
<input type='submit' value='Submit'>
<input type='image' src='button.png'>
```

The form.reset() method will reset all the form controls back to their initial values specified in the HTML.

A button with a type attribute of reset can also be used to do this without the need for additional scripting: