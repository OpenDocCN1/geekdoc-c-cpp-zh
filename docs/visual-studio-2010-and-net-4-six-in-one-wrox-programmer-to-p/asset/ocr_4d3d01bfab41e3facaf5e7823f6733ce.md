| ATTRIBUTE FILTER | DESCRIPTION |
|---|---|
| `[attribute^=value]` | Returns all elements whose specified attribute (if present) begins with the specified value. |
| `[attribute$=value]` | Returns all elements whose specified attribute (if present) ends with the specified value. |
| `[attribute*=value]` | Returns all elements whose specified attribute (if present) contains the specified value. |

The “All non-red albums to Blue” button uses attribute filtering to mark the albums that do not have the “red” class in their style:

```
function nonRedToBlue() {
    $("li:not([class='red'])").attr("class", "item blue");
}
```

Data form processing is a common activity in web application development. You can use the selectors and filters to access form elements. For example, you can access all buttons in a form with the following query:

```
$('form input[type=button]')
```

This query gets all <input> elements within the <form> that have their type attribute set to “button”. jQuery helps accessing form elements by defining form filters (pseudo-filters), which are summarized in Table 20-14.

# TABLE 20-14: Form Filters in jQuery

| FILTER | DESCRIPTION |
|---|---|
| `:input` | Returns all elements that have a role in collecting input data, including textarea and drop-down lists. |
| `:text` | Returns all input elements whose type attribute is text. |
| `:password` | Returns all input elements whose type attribute is password. |
| `:checkbox` | Returns all input elements whose type attribute is checkbox. |
| `:radio` | Returns all input elements whose type attribute is radio. |
| `:submit` | Returns all input elements whose type attribute is submit. |
| `:reset` | Returns all input elements whose type attribute is reset. |