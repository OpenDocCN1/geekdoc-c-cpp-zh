mentioned earlier in this section all have some issues with proper pattern matching. Most notably, the text “@-*” is considered a valid e-mail address. Such issues are still being addressed with browser vendors.

You can detect if a browser supports these new types by creating an element in JavaScript and setting the type property to “email” or “url” and then reading the value back. Older browsers automatically set unknown values back to “text”, while supporting browsers echo the correct value back. For example:

```
var input = document.createElement("input");
input.type = "email";
var isEmailSupported = (input.type == "email");
```

Keep in mind that an empty field is also considered valid unless the required attribute is applied. Also, specifying a special input type doesn’t prevent the user from entering an invalid value; it only applies some default validation.

# Numeric Ranges

In addition to “email” and “url”, there are several other new input element types defined in HTML5. These are all numeric types that expect some sort of numbers-based input: “number”, “range”, “datetime”, “datetime-local”, “date”, “month”, “week”, and “time”. These types are not well supported in browsers and as such should be used carefully, if at all. Browser vendors are working toward better cross-compatibility and more logical functionality at this time. Therefore, the information in this section is more forward-looking rather than explanatory of existing functionality.

For each of these numeric types, you can specify a min attribute (the smallest possible value), a max attribute (the largest possible value), and a step attribute (the difference between individual steps along the scale from min to max). For instance, to allow only multiples of 5 between 0 and 100, you could use:

```
<input type="number" min="0" max="100" step="5" name="count">
```

Depending on the browser, you may or may not see a spin control (up and down buttons) to automatically increment or decrement the browser.

Each of the attributes have corresponding properties on the element that are accessible (and changeable) using JavaScript. Additionally, there are two methods: stepUp() and stepDown(). These methods each accept an optional argument: the number to either subtract or add from the current value. (By default, they increment or decrement by one.) The methods have not yet been implemented by browsers but will be usable as in this example:

```
input.stepUp(); //increment by one
input.stepUp(5); //increment by five
input.stepDown(); //decrement by one
input.stepDown(10); //decrement by ten
```