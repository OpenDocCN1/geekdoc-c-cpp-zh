the jQuery framework, which allows you to select and append HTML elements without a great deal of logic.

Start with the menu code set as an unordered list:

```
<nav>
<ul>
<li>Item 1</li>
<li>Item 2</li>
</ul>
</nav>
```

Add this JavaScript to the <head> of your HTML file to specify the two separate menu types, and when to use them:

```
<script type="text/javascript">
// Create the dropdown base
$("nav a").addClass("mm-add");

$("<select />").appendTo("nav");

// Create default option "Go to..."
$("<option />", {
"selected": "selected",
"value" : "",
"text": "Go to..."
}).appendTo("nav select");

// Populate dropdown with menu items
$("nav a.mm-add").each(function() {
var el = $(this);
$("<option />", {
"value" : el.attr("href"),
"text" : el.text()
}).appendTo("nav select");
});

// Make sure it all works
$("nav select").change(function() {
window.location = $(this).find("option:selected").val();
});
</script>
```

This technique is a great option for creating a space-saving mobile menu. Thanks to Chris Coyier of CSS-tricks.com (http://css-tricks.com/convert-menu-to-dropdown) for creating this technique. Figures 5-10, 5-11, and 5-12 show this technique in action, switching menu styles from unordered list to drop-down list, between desktop and mobile.