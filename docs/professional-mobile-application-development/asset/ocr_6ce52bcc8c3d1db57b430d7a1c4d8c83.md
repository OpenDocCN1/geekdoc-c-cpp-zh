# Retina Images

With iPhone 4’s retina display added to the mix, the best way to create images for mobile websites has now changed. Gone are the days of the 72dpi standard web image. Because the retina display doubles the potential resolution users can see, simply double the size of your `` source files to serve retina resolution images. To display an icon at 32x32 pixels, create the file at 64x64 pixels, and set the image size properties to 32x32:

```
<img src="my-icon.png" width="32px" height="32px" />
```

It is important to note that this will serve double the amount of data that can be used on non-retina displays. You can also use media queries to target iPhone 4’s retina display and serve only the double resolution images to applicable devices:

```
<link rel="stylesheet" type="text/css" href="/retina.css" media="all and (-webkit-min-device-pixel-ratio: 2)" />
```

Then, in the retina-specific CSS, you can load a background image that is 64x64 pixels, and specify its dimensions as 32x32 using the `background-size` CSS property.

# Detection and Redirection

To redirect users to the mobile website, you can use a basic JavaScript option based on screen size, similar to using media queries:

```
<script type="text/javascript">
<!--
if (screen.width <= 500) {
document.location = "mobile.html";
}
//-->
</script>
```

This redirects users to your mobile website homepage when their screen widths are below the set dimensions. In this example, `mobile.html` is the mobile homepage file, which will be displayed when the website is viewed from any screen less than 500px wide — whether tablet or phone.

Users can also be redirected through JavaScript that detects the user agent. Several scripts are available to use, depending on the language with which your website is built. http://detectmobilebrowsers.com has a collection of downloadable scripts for fifteen different languages.

# Link Back to the Desktop Site

Generally, content is greatly reduced on a dedicated mobile website compared to the desktop website, so it is important to provide a link back to the regular website version. Because a dedicated mobile website has a unique URL, it’s easy to add links between the two versions. Use a media query and `display:none` to ensure the link to the desktop version appears only when someone is viewing the site from a mobile device.