specific color associated with it, we use a rule for each pseudoclass as shown in the code example. The pseudoclass inherits the style of the parent rule, unless the rule for the pseudoclass specifically overrides that rule. In other words, all the pseudoclasses in the previous example will be Verdana bold (and not underlined). If, however, we had used the following rule for the hover pseudoclass, the text would display in Comic Sans when users hovered over it (if, in fact, the user has the Comic Sans font installed):

```
a:hover {
 font-family: "Comic Sans MS";
 color: #E83A3E;
 }
```

Additionally, because the active and hover pseudoclasses use the same font color, you can combine style rules for them:

```
a:hover, a:active {
 color: #E83A3E;
 }
```

Listing 7.4 puts these code snippets together to produce a page using styled pseudoclasses; the results of this code can be seen in Figure 7.5.

# LISTING 7.4. Using Styles to Display Link Pseudoclasses

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Sample Link Style</title>
<style type="text/css">
a {
 font-family: Verdana, sans-serif;
 font-weight: bold;
 text-decoration: none;
 }
a:link {
 color: #6479A0;
 }
a:visited {
 color: #CCCCC;
 }
a:hover, a:active {
 color: #FF0800;
 }
</style>
</head>
```