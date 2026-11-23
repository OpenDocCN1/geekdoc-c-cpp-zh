# Review Your Content

Once the basic template of your mobile site is set up — header, footer, site width, and columns — review the content and make sure everything is where it should be. Text-heavy pages should not have many issues. Custom website features, such as an events calendar or a contact form, may need a bit of caressing.

# Scale Media

A common element that may break out of mobile site constraints is images. If you have a containing div set to 300px, and an image that is, or has dimensions set to, 400px wide, the image will extend outside of the div to maintain its full size. Luckily, there is a quick fix to apply to all of the images on your site:

```
img {
    max-width: 100%;
}
```

This little bit of CSS ensures that no images break outside of any surrounding div, and all modern browsers will scale down content proportionally that have a max-width set. The max-width: 100% CSS property can also be applied to other media such as video, object, and embed to constrain the size at which they are displayed.

Once again, scaling an image using CSS does not change the size of the media that has to be loaded by the browser. A 600x400, 200k image shown at 300x200 on mobile is still a 200k element loading on the website. Some tools have emerged lately that can help improve bandwidth by changing the actual size of media files on mobile devices.

# Adaptive Images

Adaptive Images (http://adaptive-images.com) from Matt Wilcox is an excellent, drop-in JavaScript and PHP script solution that automatically resizes actual image file sizes to the specific dimensions at which they are viewed. This creates the ideal scenario: lightweight, easy to implement, and does all the work for you on the fly. Combining adaptive images with max-width: 100%; should cover all the bases — display and load images at the optimal size. Just follow these steps and you’re done:

+   1. Download the latest version of Adaptive Images from http://adaptive-images.com/download.htm.
+   
+   2. Add the included .htaccess and adaptive-images.php files to the server document-root folder.
+   
+   3. Add one line of JavaScript into the <head> of your site: <script>document.cookie='resolution='+Math.max(screen.width,screen.height)+'; path=/';</script>.
+   
+   4. Add your CSS Media Query values into $resolutions in the PHP file.
+   
+   5. Add images as you normally would, at their desktop website size.

This solution works only on websites using Apache 2 and PHP 5.x, but others have adapted the technique in other languages, including .NET and ColdFusion. View the download page http://adaptive-images.com/download.htm for an up-to-date listing of Adaptive Images ports and plugins.

This technique was built off an earlier option created by the Filament Group called Responsive Images (https://github.com/filamentgroup/Responsive-Images). This technique requires