# TRY IT YOURSELF

# Making a Live Search Form

One of the most impressive demonstrations of AJAX is live search: Whereas a normal search form requires that you click a button and wait for a page to load to see the results, a live search displays results within the page immediately as you type in the search field. As you type letters or press the backspace key, the results are updated instantly to make it easy to find the result you need.

Using the AJAX library you created earlier, live search is not too hard to implement. This example will use a PHP program on the server to provide the search results, and can be easily adapted to any search application.

# CAUTION

Once again, because it uses AJAX, this example requires a web server. You'll also need PHP to be installed, which it is by default by the vast majority of hosting services.

# The HTML Form

The HTML for this example simply defines a search field and leaves some room for the dynamic results. The HTML document is shown in Listing 24.5.

# LISTING 24.5 The HTML File for the Live Search Example

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Ajax Live Search Example</title>
<script type="text/javascript" src="ajax.js"></script>
</head>
<body>
<h1>Ajax Live Search Example</h1>
<form method="get" action="">
<p><strong>Search for:</strong>
<input type="text" size="40" id="searchlive" /></p>
<div id="results">
<ul id="list">
<li>Search results will display here.</li>
</ul>
</div>
</form>
<script type="text/javascript" src="search.js"></script>
</body>
</html>
```

This HTML document includes the following:

+   The <script> tag in the <head> section includes the AJAX library, ajax.js.

+   The <script> tag in the <body> section includes the search.js script, which you'll create next.