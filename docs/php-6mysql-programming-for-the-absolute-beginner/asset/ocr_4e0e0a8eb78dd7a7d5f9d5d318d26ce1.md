no actual content in this page! All the PHP program does is retrieve values for menu and item and use them to generate the page on the fly.

![](bbox=[0.09, 0.18, 0.18, 0.23])

The simpleCMS system relies heavily on CSS features including positionable elements and style classes. If you're rusty on these techniques, look through the tutorials on my website.

+   • The next include loads a page called Top.html. This page (if it exists) appears as a banner across the top of the screen. It is shown for every page in the system.

+   • The other include statements load and display the requested files inside special CSS span elements. If the CSS defines a span class called menuPanel, the $menu page contents are shown according to that style.

+   • Likewise, the $content variable displays according to an item style, if one is defined.

![](bbox=[0.09, 0.42, 0.18, 0.48])

Recall that the div and span tags are special HTML tags that are extremely useful for CSS applications. If you need a refresher on these tags or on CSS, refer to my website: www.aharrisbooks.net.

# Looking at the Header

The simpleCMS program always calls in a page called top.html. This page contains all the XHTML code necessary for starting the standards-compliant page:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="content-type" content="text/xml; charset=utf-8" />
<title>Andy's Main Page|title>
<link rel = "stylesheet"
    type = "text/css"
    href = "menuLeft.css" />
</head>
```

This code contains only the top of the page. It holds that data that will be consistent regardless of your site. If you want to change the heading, for example, you can change it in this one