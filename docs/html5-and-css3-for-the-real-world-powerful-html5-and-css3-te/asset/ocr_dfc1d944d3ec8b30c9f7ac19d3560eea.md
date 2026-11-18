We will be using an image of three arrows as the basis of our progress spinner, shown in Figure 12.13. The original can be found at openclipart.org. 11

![](bbox=[0.4, 0.15, 0.6, 0.33])

Figure 12.13. The image we'll be using for our progress indicator

# SVG Filters

To make our progress spinner match our page a bit better, we can use a filter in Inkscape to make it black and white. Start by opening the file in Inkscape, then choose Filters > Color > Monorize.

You may notice that if you test out The HTML5 Herald in an older version of IE or Safari that you notice that our black-and-white spinner is still ... in color. That's because SVG Filters are only supported in IE10 and later, and Safari 6 and later. Here's a complete list of SVG filter support:

+   - all recent versions of Chrome, Firefox, and Opera
+   - iOS 6.1+
+   - Android browser 4.4+

A safer approach would be to avoid using filters, and instead modify the color of the original image.

We can do this in Inkscape by selecting the three arrows in the spinner.svg image, and then selecting Object > Fill and Stroke. The Fill and Stroke menu will appear on the right-hand side of the screen, as seen in Figure 12.14.