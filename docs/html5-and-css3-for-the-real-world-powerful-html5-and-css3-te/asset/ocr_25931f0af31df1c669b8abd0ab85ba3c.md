You can employ the :disabled pseudo-class in your CSS to style disabled form controls, and use either :enabled or :not(:disabled) pseudo-classes to target form controls that aren't disabled.

Form controls with the disabled attribute aren't submitted along with the form so their values will be inaccessible to your form processing code on the server side. If you want a form value that users are unable to edit but can still see and submit, use the readonly attribute.

# ## The readonly Attribute

The readonly attribute is similar to the disabled attribute: it makes it impossible for the user to edit the form field. Unlike disabled, however, the field can receive focus and its value is submitted with the form.

In a comments form, we may want to include the URL of the current page or the title of the article that is being commented on, letting the user know that we're collecting this data without allowing them to change it:

```
```html
<label for="about">Article Title</label>
<input type="text" name="about" id="about" readonly
value="http://www.thehtml5herald.com/register.html">
```
```

# ## The multiple Attribute

The multiple attribute, if present, indicates that multiple values can be entered in a form control. While it was available in previous versions of HTML, it only applied to the select element. In HTML5, it can be added to file, email, and range input types as well. If present, the user can select more than one file, include several comma-separated email addresses, or have a range with two sliders.

While multiple file input is supported in all browsers since mobile Safari 7 and IE10, the multiple attribute on range input is yet to be supported anywhere at the time of writing.

> **Spaces or commas?**
> 
> You may notice that the iOS touch keyboard for email inputs includes a space.
> Of course, spaces aren't permitted in email addresses, but browsers allow you to