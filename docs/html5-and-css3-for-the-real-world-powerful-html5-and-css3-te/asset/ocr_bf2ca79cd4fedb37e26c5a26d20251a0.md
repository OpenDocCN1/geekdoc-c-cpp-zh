+   - time
+   - number
+   - range
+   - color

HTML5.1 and the WHATWG HTML Living Standard includes four additional date input types, three of which are well supported in modern browsers:

+   - datetime-local
+   - month
+   - week
+   - datetime (not supported in any browser)

Let's look at each of these new types in detail, and see how we can put them to use.

# Search

The search input type (type="search") provides a search field—a one-line text input control for entering one or more search terms. The spec states:

> The difference between the text state and the search state is primarily stylistic: on platforms where search fields are distinguished from regular text fields, the search state might result in an appearance consistent with the platform's search fields rather than appearing like a regular text field.

Many browsers style search inputs in a manner consistent with the browser or the operating system's search boxes. Currently, Chrome, Safari, Opera, and IE have added the ability to clear the input with the click of a mouse by providing an × icon once text is entered into the field, as shown in Figure 4.5. The date/time input types are also clearable in Chrome and Opera, and IE11 includes an × icon to clear most input types now, including inputs of type text.