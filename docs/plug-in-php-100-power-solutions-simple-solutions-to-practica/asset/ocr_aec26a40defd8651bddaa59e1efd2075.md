The main way you add styling to a web page is similar to including JavaScript; you insert the required statements in the head of a web page between the <head> and </head> tags. To change the style of the <h1> tag you might use the following code:

```
<style>
h1 { color:red; font-size:3em; font-family:Arial }
</style>
```

Within an HTML page this might look like the following (see Figure 2-3):

```
<html>
<head>
<style>
h1 { color:red; font-size:3em; font-family:Arial }
</style>
</head>

<title>Hello World</title>
<body>
<h1>Hello there</h1>
</body>
</html>
```

Or you can use one of the preferred methods of including a style sheet, which is particularly useful when you wish to style a whole site, rather than a single page.

The first way you can do this is by using the CSS @import directive, in place of a sequence of style statements, like this:

```
<style>
@import url("*css/styles.css");
</style>
```

This statement tells the browser to fetch a style sheet with the name styles.css from the /css folder. The @import command is quite flexible in that you can create style sheets that themselves pull in other style sheets, and so on. Just make sure that there are no <style> or </style> tags in any of your external style sheets or they will not work.

![](bbox=[0.303, 0.692, 0.861, 0.912])

Figure 2-3 Styling the <h1> tag, with the original style shown in the smaller window