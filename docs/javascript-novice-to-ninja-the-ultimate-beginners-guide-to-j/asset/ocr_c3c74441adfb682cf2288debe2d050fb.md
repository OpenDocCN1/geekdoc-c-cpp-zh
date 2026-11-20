# The placeholder Attribute

Similar functionality can be produced in modern browsers using the `placeholder` attribute in the HTML markup. Simply change the input field to the following in `search.html`:

```
<input type='text' name='search-box' placeholder='Search → Here'>
```

This has slightly different behavior in that the placeholder text is not actually a value of the input field, so it won't be submitted as the field's value if the user fails to fill it in.

# Form Controls

In our previous search example, we only used the `input` and `button` form controls. But there are others that can help to make our web pages more interactive.

Some common types of form control are:

+   <input> fields, including text, passwords, check boxes, radio buttons, and file uploads

+   <select> menus for drop-down lists of options

+   <textarea> elements for longer text entry

+   <button> elements for submitting and resetting forms

To demonstrate all these HTML form controls, we'll create another form that contains all these elements. Back in Chapter 5, we created a superman object that had lots of properties associated with the Man of Steel. We're going to design a form that allows a user to enter all these details into a browser, so we'll create a similar hero object that describes a superhero (or villain).

Create a new project folder that contains the following code in a file called `hero.html`: