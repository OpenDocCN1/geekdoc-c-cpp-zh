# LISTING 7.1 Setting Anchor Points by Using the <a> Tag with an id Attribute

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Alphabetical Shakespeare</title>
</head>
<body>
<h1><a id="top"></a>First Lines of Shakespearean Sonnets</h1>
<p>Don't you just hate when you go a-courting, and you're down
on one knee about to rattle off a totally romantic Shakespearean
sonnet, and zap! You space it. <em>Um... Well, it was, uh... I think it
started with a B... </em></p>
<p>Well, apparent thou no longer the dark. Simply refer to this page,
click on the first letter of the sonnet you want, and get an instant
reminder of the first line to get you started. <em>Beshrew that
heart that makes my heart to groan for!</em></p>
<h2 style="text-align:center">Alphabetical Index</h2>
<h3 style="text-align:center">
<a href="#A">A</a> <a href="#B">B</a> <a href="#C">C</a> <a href="#D">D</a> /
<a href="#E">E</a> <a href="#F">F</a> <a href="#G">G</a> <a href="#H">H</a> /
<a href="#I">I</a> <a href="#J">J</a> <a href="#K">K</a> <a href="#L">L</a> /
<a href="#M">M</a> <a href="#N">N</a> <a href="#O">O</a> <a href="#P">P</a> /
<a href="#Q">Q</a> <a href="#R">R</a> <a href="#S">S</a> <a href="#T">T</a> /
<a href="#U">U</a> <a href="#V">V</a> <a href="#W">W</a> <a href="#X">X</a> /
<a href="#Y">Y</a> <a href="#Z">Z</a>
</h3>
<hr />
<h3><a id="A"></a>A</h3>
<li>A woman's face with nature's own hand painted,</li>
<li>Accuse me thus, that I have scanted all, </li>
<li>Against my love shall be as I am now,</li>
<li>Against that time (if ever that time come)</li>
<li>Ah wherefore with infection should he live, </li>
<li>Alack what poverty my muse brings forth, </li>
<li>Alas 'tis true, I have gone here and there, </li>
<li>As a decrepit father takes delight, </li>
<li>As an unperfect actor on the stage, </li>
<li>As fast as thou shalt wane, so fast thou grow'st, </li>
</ul>
<p><a href="#top">Return to Index.</a></p>
</body>
</html>
```

> **NOTE**
> Near the end of Listing 7.1 you will see a line that reads:
> `<!-- continue with the alphabet -->`
> This text (an HTML comment) will appear in your source code,
> but will not be displayed by the browser. You can learn more
> about commenting your code in Chapter 27.

> **CAUTION**
> Anchor names specified via the id attribute in the <a> tag must
> start with an alphanumeric character. So, if you want to
> simply number the IDs of anchors, be sure to start them
> with text (as in photo1, photo2, and so on) instead of just 1, 2,
> and so on. Purely numeric anchor IDs will work in browsers,
> but they don't qualify as valid XHTML code.