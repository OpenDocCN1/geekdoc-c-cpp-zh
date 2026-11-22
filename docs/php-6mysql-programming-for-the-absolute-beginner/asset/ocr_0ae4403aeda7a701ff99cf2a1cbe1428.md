# IN THE REAL WORLD

What about browsers that don't support CSS? Some would argue that a table-based approach to layout (as PHP-Nuke and many other CMS tools use) would work across more browsers than this CSS-centric approach. While it's true some older browsers support tables but not CSS, tables have their own problems as page layout tools.

Tables were never really designed for that purpose, so to get a layout exactly like you want, you often have to build a Byzantine complex of tables nested within tables, with all sorts of odd colspan tricks and invisible borders.

The positional CSS elements were invented partially to provide a simpler, more uniform solution to page layout headaches. It's rare now to encounter a browser that can't handle CSS, and CSS is by all measures a better way to handle layout than tables.

Of course, this CSS code is just a sample, and you can modify it to your own purposes. The key is to see how CSS can be integrated into your design from the beginning.

# Inspecting the Menu System

The real key to the simpleCMS is the way it's used. Each page that the user sees is a combination of three different HTML pages: a banner, menu, and content page. The simpleCMS.php program puts these three elements together according to a specific style sheet. For this example, presume that the CSS style and banner remain the same for every system-displayed page. (This is usually the behavior you want.) In other words, each page is derived from a template, much like objects are derived from classes.

You never directly link to any of the pages in your system. Instead, you link to the simpleCMS.php program and pass the content file (and menu file, if you want) you want displayed. Recall that simpleCMS requires two parameters. Most PHP programs get their parameters from HTML forms, but you may remember from Chapter 2, "Using Variables and Input," that parameters can be sent through the URL via the GET protocol. You can make any page display as an element of your CMS by calling it as a parameter.

To clarify, take a look at the menu.html code:

```
<h3>Main Menu</h3>
<ul>
<li><a href = "simpleCMS.php?content=default.html">
```