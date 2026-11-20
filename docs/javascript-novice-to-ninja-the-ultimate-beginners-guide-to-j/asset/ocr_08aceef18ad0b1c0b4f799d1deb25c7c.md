# This is a Specific and Perhaps Unrealistic Example

This was a very specific example of inline form validation – checking to see if an input field began with the letter “X”, and it was only applied to one element.

In a real application, you might end up having to validate many different elements according to various different rules. If this is the case, it would make sense to write some more generic addError() and removeError() functions to deal with the different types of validation you might want to apply to the various elements in a form.

# Disabling the Submit Button

Another useful technique that can aid usability is to disable the submit button if there are errors on the form. If the submit button is disabled then no action is taken when it’s clicked. Most browsers will also display it in a lighter color to indicate that it cannot be clicked on. This prevents users from submitting a form containing any errors.

A submit button can be disable by added the disabled attribute to the <input> element:

```
<button type='submit' id='submit'>
-> disabled>Submit</button>
```

This can be changed programmatically using the disabled property of the <button> element. The following function will disable the button if an input field is empty:

```
function disableSubmit(event) {
 if(event.target.value == ""){
 document.getElementById('submit').disabled = true;
 } else {
 document.getElementById('submit').disabled = false;
 }
}
```