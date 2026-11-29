The following is a rough outline of how to approach this problem step-by-step:

+   1. Write the index page without its hit counter. This page has no PHP code in it, so it will be simpler to write.
+   2. Apply basic styles to the index page with CSS.
+   3. Add the hit counter to the index page.
+   4. Write a basic HTML skeleton of the word-of-the-day page.
+   5. Add any interactive PHP content to that page, such as looking up the random word and displaying it.

# 5.5.1 Index Page

First let's tackle the index page. This will be stored as index.php; this file name is useful because it has special meaning to the web server. A file with a name of index.html or index.php is used as a default file name on a web server if you don't specify a file name. So, for example, if I later uploaded my index.php page to the web server at http://www.example.com/, you can view the page by typing either http://www.example.com/index.php or the shorter http://www.example.com/ (without a filename).

# Initial HTML Content

Let's write an initial stub version of this page, ignoring the hit counter for the moment. Its code is shown in Example 5.78. Referring back to Figure 5.4, the page consists of a level-1 heading, an explanatory paragraph, a link to the word-of-the-day page, and a paragraph showing the hit counter value. We'll also link to a style sheet named word.css that contains the CSS styles for both pages. For now, we'll just place a ??? where the hit counter should go.

For now, we'll just place a ??? where the hit counter should go.

```
<!DOCTYPE html>
<html>
<head>
<title>Word of the Day</title>
<link href="word.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>GRE Vocab Word of the Day</h1>
<p>
Welcome to Jessica's GRE vocab word of the day page! Each time you visit, a random word and its definition will be shown.
</p>
<p><a href="word.php">See my word of the day!</a></p>
<hr />
<p>This page has been accessed ??? times.</p>
</body>
</html>
```

Example 5.78 Initial version of index.php

# Basic Styles for Index Page

The CSS rules are fairly simple; just some font/color settings to give the page a clean appearance. Example 5.79 shows the complete CSS file.