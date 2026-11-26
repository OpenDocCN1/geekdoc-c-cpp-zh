# NOTE

The float style property is actually more powerful than described here, and, in fact, applies to more than just images. You can use the float style property creatively to arrive at some interesting page layouts, as you’ll learn later in the book.

# NOTE

Notice the addition of padding in the style attribute for both `<img />` tags used in Listing 8.3. This padding provides some breathing room between the image and the text—6 pixels on all four sides of the image. You will learn more about padding in Chapter 9, “Working with Margins, Padding, Alignment, and Floating.”

You can also wrap text around images by using the float style property directly within the `<img />` tag.

In Listing 8.3, `<img style="float:left" />` aligns the first image to the left and wraps text around the right side of it, as you might expect. Similarly, `<img style="float:right" />` aligns the second image to the right and wraps text around the left side of it. Figure 8.14 shows how these images align on a web page. There is no concept of floating an image to the center because there would be no way to determine how to wrap text on each side of it.

# LISTING 8.3 Using text-align Styles to Align Images on a Web Page

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>More Spectacular Yosemite Views</title>
</head>

<body>
<h1>More Spectacular Yosemite Views</h1>
<p><img src="elcap_sm.jpg" alt="El Capitan" width="100"
height="75" style="float:left;" padding: 6px;"/>El
Capitan</strong> is a 3,000-foot (910 m) vertical rock formation
in Yosemite National Park, located on the north side of Yosemite
Valley, near its western end. The granite monolith is one of the
world’s favorite challenges for rock climbers. The formation was
named “El Capitan” by the Mariposa Battalion when it explored the
valley in 1851.<p/>
<p><img src="tunnelview_sm.jpg" alt="Tunnel View" width="100"
Height="60" style="float:right;" padding: 6px;"/>Tunnel
View</strong> is a viewpoint on State Route 41 located directly east
of the Wawona Tunnel as one enters Yosemite Valley from the south.
The view looks east into Yosemite Valley including the southwest face
of El Capitan, Half Dome, and Bridalveil Falls. This is, to many, the
first views of the popular attractions in Yosemite.</p>
</body>
</html>
```