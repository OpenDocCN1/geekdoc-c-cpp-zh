```
rgba(144, 144, 144, 1) 0%,
rgba(72,72,72,1) 50%);
}
```

The center of the circle is 30% from the left, and 120% from the top, so it's actually below the bottom edge of the container. We've included two color stops for the color #484848—or rgba(72,72,72)—and #909090—or rgba(144,144,144).

And here's the SVG file used as a fallback:

```
<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.0//EN"
"http://www.w3.org/TR/2001/REC-SVG-20010904/DTD/svg10.dtd">
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="
http://www.w3.org/1999/xlink" version="1.1">
<title>Button Gradient</title>
<defs>
<radialGradient id="grad" cx="30%" cy="120%" fx="30%" fy="120%"
r="50%" gradientUnits="userSpaceOnUse">
<stop offset="0" stop-color="#990909" />
<stop offset="1" stop-color="#484848" />
</radialGradient>
</defs>
<rect x="0%" y="0%" width="100%" height="100%"
style="fill:url(#grad)" />
</svg>
```

The syntax is fairly explanatory, but we'll cover SVG in Chapter 12 anyway. Keep in mind that you can also leverage background-position and background-size for your design.

# Repeating Gradients

Sometimes you'll find yourself wanting to create a gradient pattern that repeats over the background of an element. While recurring linear gradients can be created by repeating the background image (with background-repeat), there's no equivalent way to easily create repeating radial gradients. Fortunately, CSS3 comes to the rescue with both a repeating-linear-gradient and a repeating-radial-gradient syntax. The vendor-prefixed repeating-linear-gradient syntax is supported in Firefox 3.6+, Safari 5.0.3+, Chrome 10+, and Opera 11.10+, and unprefixed since IE10,