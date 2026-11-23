

## 输入模式

The pattern attribute was introduced for text fields in HTML5. This attribute specifies a regular expression with which the input value must match. For example, to allow only numbers in a text field, the following code applies this constraint:

```
<input type="text" pattern="\d+" name="count">
```

Note that ^ and $ are assumed at the beginning and end of the pattern, respectively. That means the input must exactly match the pattern from beginning to end.

As with the alternate input types, specifying a pattern does not prevent the user from entering invalid text. The pattern is applied to the value, and the browser then knows if the value is valid or not. You can read the pattern by accessing the pattern property:

```
var pattern = document.forms[0].elements['count'].pattern;
```

You can also test to see if the browser supports the pattern attribute using this code snippet:

```
var isPatternSupported = "pattern" in document.createElement("input");
```

## 检查有效性

You can check if any given field on the form is valid by using the checkValidity() method. This method is provided on all elements and returns true if the field’s value is valid or false if not. Whether or not a field is valid is based on the conditions previously mentioned in this section, so a required field without a value is considered invalid, and a field whose value does not match the pattern attribute is considered invalid. For example:

if (document.forms[0].elements[0].checkValidity()) {
//field is valid, proceed
} else {
//field is invalid
}

To check if the entire form is valid, you can use the checkValidity() method on the form itself. This method returns true if all form fields are valid and false if even one is not:

```
if(document.forms[0].checkValidity()){
//form is valid, proceed
} else {
//form field is invalid
}
```

While checkValidity() simply tells you if a field is valid or not, the validity property indicates exactly why the field is valid or invalid. This object has a series of properties that return a Boolean value:

- customError — true if setCustomValidity() was set, false if not.
- patternMismatch — true if the value doesn't match the specified pattern attribute.
- rangeOverflow — true if the value is larger than the max value.
- rangeUnderflow — true if the value is smaller than the min value.
- stepMismatch — true if the value isn't correct given the step attribute in combination with min and max.
- tooLong — true if the value has more characters than allowed by the maxlength property.
- Some browsers, such as Firefox 4, automatically constrain the character count, and so this value may always be false.
- typeMismatch — value is not in the required format of either “email” or “url”.
- valid — true if every other property is false. Same value that is required by checkValidity().
- valueMissing — true if the field is marked as required and there is no value.

Therefore, you may wish to check the validity of a form field using validity to get more specific information, as in the following code:

```
if (input.validity && !input.validity.valid) {
    if (input.validity.valueMissing) {
        alert("Please specify a value.")
    } else if (input.validity.typeMismatch) {
        alert("Please enter an email address.")
    } else {
        alert("Value is invalid.");
    }
}
```

## 禁用验证

You can instruct a form not to apply any validation to a form by specifying the novalidate attribute:

```
<form method="post" action="signup.php" novalidate>
    <!-- form elements here -->
</form>
```

This value can also be retrieved or set by using the JavaScript property noValidate, which is set to true if the attribute is present and false if the attribute is omitted:

```
document.forms[0].noValidate = true; // turn off validation
```

If there are multiple submit buttons in a form, you can specify that the form not validate when a particular submit button is used by adding the formnovalidate attribute to the button itself:

```
<form method="post" action="foo.php">
    <!-- form elements here -->
    <input type="submit" value="Regular Submit">
    <input type="submit" formnovalidate name="btnNoValidate"
           value="Non-validating Submit">
</form>
```

In this example, the first submit button will cause the form to validate as usual while the second disables validation when submitting. You can also set this property using JavaScript:

```
//turn off validation
document.forms[0].elements['btnNoValidate'].formNoValidate = true;
```

## 脚本操作选择框

Select boxes are created using the `<select>` and `<option>` elements. To allow for easier interaction with the control, the `HTMLSelectElement` type provides the following properties and methods in addition to those that are available on all form fields:

- add(newOption, relOption) — Adds a new `<option>` element to the control before the related option.
- multiple — A Boolean value indicating if multiple selections are allowed; equivalent to the HTML `multiple` attribute.
- options — An `HTMLCollection` of `<option>` elements in the control.
- remove(index) — Removes the option in the given position.
- selectedIndex — The zero-based index of the selected option or -1 if no options are selected. For select boxes that allow multiple selections, this is always the first option in the selection.
- size — The number of rows visible in the select box; equivalent to the HTML `size` attribute.

The `type` property for a select box is either “select-one” or “select-multiple”, depending on the absence or presence of the `multiple` attribute. The option that is currently selected determines a select box’s value property according to the following rules:

- If there is no option selected, the value of a select box is an empty string.
- If an option is selected and it has a `value` attribute specified, then the select box’s value is the value attribute of the selected option. This is true even if the value attribute is an empty string.
- If an option is selected and it doesn’t have a `value` attribute specified, then the select box’s value is the text of the option.
- If multiple options are selected, then the select box’s value is taken from the first selected option according to the previous two rules.

Consider the following select box:

```
<select name="location" id="selLocation">
    <option value="Sunnyvale, CA">Sunnyvale</option>
    <option value="Los Angeles, CA">Los Angeles</option>
    <option value="Mountain View, CA">Mountain View</option>
    <option value="">China</option>
    <option value="Australia">Australia</option>
</select>
```

If the first option in this select box is selected, the value of the field is "Sunnyvale, CA". If the option with the text "China" is selected, then the field's value is an empty string because the value attribute is empty. If the last option is selected, then the value is "Australia" because there is no value attribute specified on the `<option>`.

Each `<option>` element is represented in the DOM by an `HTMLOptionElement` object. The `HTMLOptionElement` type adds the following properties for easier data access:

- `index` — The option's index inside the `options` collection.
- `label` — The option's label; equivalent to the HTML `label` attribute.
- `selected` — A Boolean value used to indicate if the option is selected. Set this property to `true` to select an option.
- `text` — The option's text.
- `value` — The option's value (equivalent to the HTML `value` attribute).

Most of the `<option>` properties are used for faster access to the option data. Normal DOM functionality can be used to access this information, but it's quite inefficient, as this example shows:

```
var selectbox = document.forms[0].elements["location"];

//not recommended
var text = selectbox.options[0].firstChild.nodeValue; //option text
var value = selectbox.options[0].getAttribute("value"); //option value
```

This code gets the text and value of the first option in the select box using standard DOM techniques. Compare this to using the special option properties:

```
var selectbox = document.forms[0].elements["location"];

//preferred
var text = selectbox.options[0].text; //option text
var value = selectbox.options[0].value; //option value
```

When dealing with options, it's best to use the option-specific properties because they are well supported across all browsers. The exact interactions of form controls may vary from browser to browser when manipulating DOM nodes. It is not recommended to change the text or values of `<option>` elements by using standard DOM techniques.

As a final note, there is a difference in the way the `change` event is used for select boxes. As opposed to other form fields, which fire the `change` event after the value has changed and the field loses focus, the `change` event fires on select boxes as soon as an option is selected.

> There are differences in what the `value` property returns across browsers. The `value` property is always equal to the `value` attribute in all browsers. When the `value` attribute is not specified, Internet Explorer 8 and earlier versions return an empty string, whereas Internet Explorer 9+, Safari, Firefox, Chrome, and Opera return the same value as `text`.

