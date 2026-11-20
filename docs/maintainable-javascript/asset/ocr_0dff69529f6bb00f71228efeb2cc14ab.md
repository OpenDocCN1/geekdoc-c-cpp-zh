```
div.innerHTML = result.replace(/^\s*/, "");
list.appendChild(div.firstChild);
}
// usage
addItem("/item/4", "Fourth item");
```

One of the changes in this version of the function is to strip any leading white space that may be in the template. This extra white space occurs because the template is on the line after the opening `<script>` tag. Injecting the template as-is would result in a white space text node being created inside `<div>`, and that text node would end up being added to the list instead of the `<li>`.

# Alternative #3: Complex Client-Side Templates

The templating format used in the previous section is quite simplistic and doesn't do any escaping. For more robust templating, you may want to consider a solution such as Handlebars. Handlebars is a complete client-side templating system designed to work with JavaScript in the browser.

Handlebars templates use double braces to indicate placeholders. Here's a Handlebars version of the template from the previous section:

```
<li><a href="{{url}}">{{text}}</a></li>
```

The placeholders in Handlebars templates are named so they correspond to named values in JavaScript. Handlebars suggests embedding the template in an HTML page using a `<script>` element with a type of `text/x-handlebars-template`:

```
<script type="text/x-handlebars-template" id="list-item">
<li><a href="{{url}}">{{text}}</a></li>
</script>
```

To use the template, you first must include the Handlebars JavaScript library on your page, which creates a global variable called Handlebars that is used to compile the template text into a function:

```
var script = document.getElementById("list-item"),
    templateText = script.text,
    template = Handlebars.compile(script.text);
```

The variable template now contains a function that, when executed, returns a formatted string. All you need to do is pass in an object containing the properties name and url:

```
var result = template({
    text: "Fourth item",
    url: "/item/4"
});
```

As part of formatting the result, the arguments are automatically HTML-escaped, preventing security issues and ensuring that simple text values don't break your markup. For example, the character "&" is automatically escaped to &amp;.