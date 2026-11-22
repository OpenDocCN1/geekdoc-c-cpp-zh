
![](img/0491b556bd59d854a92ff3f00714cc3a_323_0.png)

**FIGURE 8.2**
WordPress is a popular blogging CMS.

## Drupal

Drupal (http://drupal.org/) is a third popular CMS. It is often used to form the basis of community sites, with features like forums and blogging. Drupal is currently one of the most popular CMS systems in use. Figure 8.3 shows a Drupal site.

![](img/0491b556bd59d854a92ff3f00714cc3a_323_1.png)

**FIGURE 8.3**
Drupal is one of the most popular CMS packages.

Regardless of the particular CMS, the general concepts are the same. A CMS system is nothing more than a data structure of some sort controlled by a series of PHP programs. All the content is stored in a database or other format, and the job of the PHP programs is to generate custom pages on the fly from the data sources.

Most CMS systems have multiple levels of access, so the administrator can make changes that the ordinary users cannot.

Any user with appropriate access (determined by the administrator) can alter content by adding news items, surveys, links, and other elements. Additionally, authorized users can change the site's overall appearance by choosing a new theme, which could include new colors, fonts, icons, and layout.

The simple CMS systems you'll build in this chapter aren't quite as sophisticated as the big boys, but they do have all the same key features, especially the ability to separate and re-use content.

As of this writing, none of the major CMS systems have been completely tested in PHP 6 (because I'm writing this book before the official release of PHP 6). For that reason, my screenshots were taken on an older system. The open-source scene tends to react very quickly to new releases, so you can expect to see new versions of all the CMS packages shortly after the final release.

## INTRODUCING SIMPLECMS

The CMS programs already described are powerful, but they can be overkill for many personal websites. Also, many of the CMS systems still cling to outmoded practices like table-based layout.

I wanted to create a lightweight content management system that provided many of the core features a more complex system provides, but be easier to build and maintain. I actually created two related CMSs, which I describe in the rest of this chapter.

The simpleCMS system is easy to use and modify and adds tremendous flexibility.

## Viewing Pages from a User's Perspective

A CMS system is designed to be changed, so although I can show an example of a site using the system, the actual possibilities are much larger than a particular figure will show. Still, Figure 8.4 illustrates how my web page looks using simpleCMS.

![](img/0491b556bd59d854a92ff3f00714cc3a_325_0.png)

**FIGURE 8.4**
While this looks like an ordinary page, it was created with a CMS.

This page has a couple of interesting features. It follows a fairly standard design, with three primary segments of the page. A standard banner goes across the top of the page. This banner remains the same even when other parts of the page change. A list of links, which acts as a menu, occupies the left side. You can use multiple menus to support a complex web hierarchy. The page's main section contains dynamic content. This part of the page will change frequently. When it changes, however, the other parts of the page will not. The HTML code for the page is combined from three different HTML pages and one CSS style. One (surprisingly simple) PHP script controls all the action.

> **COULDN'T I GET THE SAME EFFECT WITH FRAMES?**
> 
> HTML frames were originally designed to allow the same sort of functionality, but frames have proven to be extremely frustrating for both users and developers. It's reasonably easy to create a frame-based website, but much harder to build such a site that behaves well. If you've traversed the web for any time, you've bumped into those frames within frames that eventually eat your entire screen away. The Back button acts unpredictably inside a frame context, and it's difficult to maintain a consistent style across multiple frames. While simpleCMS looks like a frameset, it's actually all one XHTML file generated from a number of smaller files.

## Examining the PHP Code

Look at the source code for simpleCMS, which is extraordinarily simple:

```
<?php
//Simple CMS
//Extremely Simple CMS system
//Andy Harris for PHP/MySQL 3rd Ed.

//retrieve variables
if (filter_has_var(INPUT_GET, "menu")) {
$menu = filter_input(INPUT_GET, "menu");
} else {
$menu = "menu.html";
} // end if

if (filter_has_var(INPUT_GET, "content")) {
$content = filter_input(INPUT_GET, "content");
} else {
$content = "default.html";
} // end if

include ("top.html");

print "<div class = \"menuPanel\">\n";
include ($menu);
print "</div> \n";

print "<div class = \"item\">\n";
include ($content);
print "</div> \n";

?>
</body>
</html>
```

The code expects two parameters. These parameters are both URLs for HTML files that are displayed by the system. A default value is supplied if either parameter is blank. The core of the program is a series of include statements, which loads and displays a file. Note that there's no actual content in this page! All the PHP program does is retrieve values for menu and item and use them to generate the page on the fly.

![](img/0491b556bd59d854a92ff3f00714cc3a_327_0.png)

The simpleCMS system relies heavily on CSS features including positionable elements and style classes. If you're rusty on these techniques, look through the tutorials on my website.

- The next include loads a page called Top.html. This page (if it exists) appears as a banner across the top of the screen. It is shown for every page in the system.

- The other include statements load and display the requested files inside special CSS span elements. If the CSS defines a span class called menuPanel, the $menu page contents are shown according to that style.

- Likewise, the $content variable displays according to an item style, if one is defined.

![](img/0491b556bd59d854a92ff3f00714cc3a_327_1.png)

Recall that the div and span tags are special HTML tags that are extremely useful for CSS applications. If you need a refresher on these tags or on CSS, refer to my website: www.aharrisbooks.net.

## Looking at the Header

The simpleCMS program always calls in a page called top.html. This page contains all the XHTML code necessary for starting the standards-compliant page:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="content-type" content="text/xml; charset=utf-8" />
<title>Andy's Main Page</title>
<link rel = "stylesheet"
    type = "text/css"
    href = "menuLeft.css" />
</head>
```

This code contains only the top of the page. It holds that data that will be consistent regardless of your site. If you want to change the heading, for example, you can change it in this one file, and it automatically changes in all pages, because you create the headline in only one place and re-use it then. Note that the heading also loads in the stylesheet.

## Viewing the CSS

In a CMS, it's critical that content and layout remain separate. I'm using CSS as my primary layout management tool. At a minimum, I need to define styles for the menu and content area, because the PHP code is placing text in these elements. You can add any other CSS elements you want.

Here's the basic CSS I used:

```
/*
this style places a menu on the left and an item section in
the center. Intended for use with CMS demos for
PHP/MySql for the Abs. Beg. Andy Harris
*/

body {
background-image: url("backgroundRed.png");
}

h1 {
color: #FFFFFF;
font-family: "Comic Sans MS";
text-align: right;
background-image: url("andyGoofy.gif");
background-position: left;
background-repeat: no-repeat;
height: 100px;
border-bottom: 3px double white;
}

.menuPanel {
float: left;
width: 22%;
color: white;
}

.menuPanel li {
```
