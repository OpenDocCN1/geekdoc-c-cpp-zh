Having mastered the concept of linking to sections of text within a single page, you can now learn to link together other pieces of web content.

# Linking Between Your Own Web Content

As you learned earlier in this chapter, you do not need to include http:// before each address specified in the href attribute when linking to content within your domain (or on the same computer, if you are viewing your site locally). When you create a link from one file to another file within the same domain or on the same computer, you don’t need to specify a complete Internet address. In fact, if the two files are stored in the same folder, you can simply use the name of the HTML file by itself:

```
<a href="page2.html">Go to Page 2.</a>
```

As an example, Listing 7.2 and Figure 7.3 show a quiz page with a link to the answers page shown in Listing 7.3 and Figure 7.4. The answers page contains a link back to the quiz page. Because the page in Listing 7.2 links to another page in the same directory, the filename can be used in place of a complete address.

# LISTING 7.2 The historyanswers.html file

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>History Quiz</title>
</head>
<body>
<h1>History Quiz</h1>
<p>Complete the following rhymes. (Example: William the Conqueror
Played cruel tricks on the Saxons in... ten sixty-six.)</p>
<ol>
<li>Columbus sailed the ocean blue in...<li>
<li>The Spanish Armada met its fate in...<li>
<li>London burnt like rotten sticks in...<li>
</ol>
<p style="text-align: center;font-weight: bold;">
<a href="historyanswers.html">Check Your Answers!</a>
</p>
</body>
</html>
```