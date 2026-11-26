# LISTING 21.2 The HTML File for the Graphic Check Box Example

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Graphic Checkboxes</title>
</head>
<body>
<h1>Graphic Checkbox Example</h1>
<form name="form1" method="post" action="">
<p><input type="checkbox" name="check1" id="check1" />
An ordinary checkbox.</p>
<p><input type="checkbox" name="check2" id="check2" />
A graphic checkbox, created with unobtrusive JavaScript.</p>
<noscript>
<form style="display:none">
<input type="text/javascript" src="checkbox.js"></script>
</noscript>
</body>
</html>
```

If you look closely at the HTML, you'll see that the two check boxes are
defined in exactly the same way with the standard <input> tag. Rather than
substitute for a check box, this script actually replaces the regular check box
with the graphic one. The script for this example is shown in Listing 21.3.

# LISTING 21.3 The JavaScript File for the Graphic Check Box Example

```
function graphicBox(box) {
// be unobtrusive
if (document.getElementById) return;
// find the object and its parent
obj = document.getElementById(box);
parent = obj.parentNode;
// hide the checkbox
obj.style.visibility = "hidden";
// create the image element and set its onclick event
img = document.createElement("img");
img.onclick = Toggle;
img.src = "unchecked.gif";
// save the checkbox id within the image ID
img.id = "img" + box;
// display the graphic checkbox
parentobj.insertBefore(img,obj);
}
function Toggle(e) {
if (e) var e=window.event;
// find the image ID
```