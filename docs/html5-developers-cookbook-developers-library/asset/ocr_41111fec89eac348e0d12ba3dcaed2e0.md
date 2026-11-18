```
<script>
document.createElement('article');
document.createElement('section');
// and so on
</script>
```

Of course, doing that for every single new HTML5 element would be a little tedious, and chances are that you would miss something. Luckily, you can use something called HTML5Shiv (http://code.google.com/p/html5shiv), written by Remy Sharp, which includes all the new elements and another bit of JavaScript called IE Print Protector (http://iecss.com/print-protector), which helps IE display HTML5 elements correctly. The “shiv” is designed to allow versions prior to IE9 to recognize the HTML5 elements and allow them to be styled using CSS.

Even though the script has conditional code within, so it runs only in IE, you might as well wrap it in a conditional comment of your own so only IE 8 and older download and run the code. This script must go in the head tag and before style sheet calls, as shown in Listing 3.1. It is up to you if you prefer to serve the html5shiv file locally or link directly to the http://googlecode.com-hosted file. Having the file locally will prevent both “resource not found” from any remote access issues and breakages due to future modifications to the JavaScript file.

# Listing 3.1 Using the HTML5 Shiv

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<!--[if lt IE 9]>
<script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
<![endif]-->
<!-- put CSS after the shiv -->
</head>
```

# Making CSS Compatible

Now that you can make IE support new HTML5 elements, you need to make it play nice with CSS. Most modern browsers know how to handle the new elements by default and without any styling; however, to make sure IE plays nice, you need to set your new elements to display: block, as shown in Listing 3.2.

# Listing 3.2 Setting Up New Elements in CSS

```
article, aside, details, figcaption, figure, footer, header, hgroup, nav, section {
display: block;
}
```