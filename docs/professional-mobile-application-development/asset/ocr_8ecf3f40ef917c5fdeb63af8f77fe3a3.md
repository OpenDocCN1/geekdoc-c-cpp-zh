# HOW YOU LINK MATTERS

An important note is that this script works only if your @media properties are defined in an existing style sheet, not when included using @import or <link>.

# Add Mobile Styles

Once the media query is in place, it's time to decide how to change the website for mobile browsers. It is a good idea to create mock-ups of how you would like your website to look on mobile, but it's important to know the limitations of this technique, and it may be helpful to test out some changes in the code first.

# Adding Your Changes to @Media

The basic process for changing your website for mobile browsers is to place CSS styles for the mobile site inside your @media tag. These styles will apply to your site when the defined media type or feature properties have been met. You can reduce the number of columns, modify the width of content areas, increase the size of buttons and links, and hide items not needed for mobile.

In the following example, you can see that the regular site header has a width of 960px. But when the site is viewed on a small, mobile screen, the media query applies a new width of 320px, which will override the original width. For the logo, an alternate mobile logo image is loaded as a CSS background image, and the size of the div is also reduced.

Here's an example of some regular website CSS, defining a header that is 960px wide and 105px tall, with a background image. The site logo is 312px by 102px, and also loaded as a background image in CSS:

```
#header {
    float:left;
    width:960px;
    height:105px;
    background:url(images/header-bg.jpg) no-repeat;
}

h1#logo, a#logo {
    width:312px;
    height:102px;
    background:url(images/logo.png) no-repeat;
    float:left;
    margin:0;
    padding:0;
}
```

Here's an example of the mobile website CSS, applied to the same elements when a browser width is under 480px wide. Now the header is set to 320px wide and 65px tall. The same float and background properties will still apply to the mobile version, but the height and width set in the media query section will override the regular CSS (as long as the regular CSS appears first in the style sheet).