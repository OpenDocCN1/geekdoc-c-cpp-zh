# Hiding and Showing Objects

In the previous example, you saw some functions that could be used to hide or show the “square.” In this section, we’ll take a closer look at hiding and showing objects within a page.

As a refresher, objects have a visibility style property that specifies whether they are currently visible within the page:

```
Object.style.visibility=’hidden’; // hides an object
Object.style.visibility=’visible’; // shows an object
```

Using this property, you can create a script that hides or shows objects in either browser. Listing 15.6 shows the HTML document for a script that allows two headings to be shown or hidden.

# LISTING 15.6 Hiding and Showing Objects

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Hiding or Showing Objects</title>
<script type="text/javascript">
function ShowHide() {
if (document.getElementById) return;
var head1 = document.getElementById("head1");
var head2 = document.getElementById("head2");
var showstyle = document.form1.head1.checked;
var hidestyle = document.form1.head2.checked;
head1.style.visibility=(showstyle) ? "visible" : "hidden";
head2.style.visibility=(showhead2) ? "visible" : "hidden";
}
</script>
</head>
<body>
<h1 id="head1">This is the first heading</h1>
<h1 id="head2">This is the second heading</h1>
<p>Using the W3C DOM, you can choose whether to show or hide
the headings on this page using the checkboxes below.</p>
<form action="" name="form1">
<input type="checkbox" name="head1"
onclick="ShowHide();" checked="checked" />
<span style="font-weight:bold">Show first heading</span><br />
<input type="checkbox" name="head2"
onclick="ShowHide();" checked="checked" />
<span style="font-weight:bold">Show second heading</span><br />
</div>
</form>
</body>
</html>
```