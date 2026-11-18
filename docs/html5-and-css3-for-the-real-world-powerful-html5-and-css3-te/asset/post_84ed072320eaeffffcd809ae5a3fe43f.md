
To accomplish this, we'll use an RGBA color of 0,0,0,0.2—in other words, solid black that's 80% transparent:

```
form {
    background: url(../images/bg-form.png) no-repeat bottom center
                rgba(0, 0, 0, 0.2);
}
```

Since Internet Explorer 8 and below lack support for RGBA, if you declare an RGBA color, make sure you precede the property value pair with the same property that includes as its value a color IE can understand. IE will render the last color it can make sense of, so it will just skip the RGBA color. Other browsers will understand both colors, but thanks to the CSS cascade, they'll overwrite the IE color with the RGBA color as it comes later.

In the aforementioned example, we're actually fine with older versions of IE having no background color, because the color we're using is mostly transparent anyway.

## HSL and HSLA

HSL stands for hue, saturation, and lightness. Unlike RGB, where you need to manipulate the saturation or brightness of a color by changing all three color values in concert, with HSL you can tweak either just the saturation or the lightness while keeping the same base hue. The syntax for HSL comprises an integer value for hue, and percentage values for saturation and lightness.

Although monitors display colors as RGB, the browser simply converts the HSL value you give it into one the monitor can display.

The hsl() declaration accepts three values:

- The hue in degrees from 0 to 359. Some examples are: 0 = red, 60 = yellow, 120 = green, 180 = cyan, 240 = blue, and 300 = magenta. Of course, feel free to use everything in between.

5 A full exploration of color theory—along with what is meant by the terms “saturation” and “lightness”—is beyond the scope of this book. If you want to read more, The Principles of Beautiful Web Design (SitePoint: Melbourne, 2014) [https://learnable.com/books/the-principles-of-beautiful-web-design-3rd-edition] includes a great primer on color.

The saturation as a percentage with 100% being the norm. Saturation of 100% will be the full hue, and saturation of 0 will give you a shade of gray—essentially causing the hue value to be ignored.

A percentage for lightness with 50% being the norm. Lightness of 100% will be white, 50% will be the actual hue, and 0% will be black.

HSL also allows for an opacity value. For example, hsla(300, 100%, 50%, 0.5) is magenta with full saturation and normal lightness, which is 50% opaque.

HSL mimics the way the human eye perceives color, so it can be more intuitive for designers to understand and, as mentioned, make adjustments a bit quicker and easier. Feel free to use whatever syntax you're most comfortable with—but remember that if you need to support IE8 or below, you'll generally want to limit yourself to hexadecimal notation.

Let's sum up with a review of all the ways to write colors in CSS. A shade of dark red can be written as:

- #800000
- maroon
- rgb(128,0,0)
- rgba(128,0,0,1.0)
- hsl(0,100%,13%)
- hsla(0,100%,13%,1.0)

Last, but certainly not least, CSS Color Module Level 3 provides us with currentColor. The currentColor keyword is equal to the current element's color property.

In CSS Colors Level 4, we get four- and eight-digit hex colors with the last digit(s) specifying transparency. hwb() and hwba() to specify colors by hue, whiteness and blackness, plus a gray() function to enable a shorter method for declaring shades of gray.

## Opacity

In addition to specifying transparency with HSLA and RGBA colors (and soon, eight-digit hexadecimal values), CSS3 provides us with the opacity property. opacity sets the opaqueness of the element on which it's declared. Similar to alpha transparency, the opacity value is a floating point number between (and including) 0 and 1. An opacity value of 0 defines the element as fully transparent, whereas an opacity value of 1 means the element is fully opaque.

Let's look at an example:

```
div.half-opaque {
    background-color: rgb(0, 0, 0);
    opacity: 0.5;
    color: #000000;
}

div.half-alpha {
    background-color: rgba(0, 0, 0, 0.5);
    color: #000000;
}
```

Though the two declaration blocks may seem identical at first glance, there's actually a key difference. While opacity sets the opacity value for an element and all of its children, a semitransparent RGBA or HSLA color has no impact on the element's other CSS properties or descendants, other than inherited properties such as text color.

Looking at the example, any text in the half-opaque div will be 50% opaque (most likely making it difficult to read). The text on the half-alpha div, though, will still be black and 100% opaque. Only the background color of that single element will be slightly opaque, as background-color is not an inherited property.

While the opacity property is a quick and easy solution for creating semitransparent elements, you should be aware of this consequence.

## Putting It into Practice

Now that we've been through all the available CSS selectors and new color types, we're ready to really start styling.

For the rest of the chapter, we'll style a small section of The HTML5 Herald front page: this will demonstrate how to add rounded corners, text shadow, and box shadow.

In the right-hand sidebar of *The HTML5 Herald*'s front page are a series of whimsical advertisements—we marked them up as `article` elements within an `aside` way back in Chapter 2. The first of these is an old “Wanted” poster-style ad, advising readers to be on the lookout for the armed and dangerous HTML5 and CSS3. The ad’s final appearance is depicted in Figure 6.1.

![](img/2b138c20966528ff3745bbe6412f8a7f_173_0.png)

Figure 6.1. Our “Wanted” ad

You’ll notice that the dark gray box in the center of the ad has a double border with rounded corners, as well as a three-dimensional “pop” to it. The text that reads “<HTML5> & {CSS3}” also has a shadow that offsets it from the background. Thanks to CSS3, all these effects can be achieved with some simple code and with no reliance on images or JavaScript. Let’s learn how it’s done.

The markup for the box is simply `<a href="...">&lt;HTML5&gt;&amp; {CSS3}&lt;/a&gt;`. Other than the HTML entities, it’s as straightforward as it gets!

Before we can apply any styles to it, we need to select it. Of course, we could just add a `class` attribute to the markup, but where’s the fun in that? We’re here to learn CSS3, so we should try and use some fancy new selectors instead.

Our box isn’t the only `a` element on the page, but it might be the only a immediately following a paragraph in the sidebar. In this case, that’s good enough to single out the box. We also know how to add some pre-CSS3 styling for the basics, so let’s do that:

```css
aside p + a {
  display: block;
  text-decoration: none;
  border: 5px double;
  color: #ffffff;
  background-color: #484848;
  text-align: center;
  font-size: 1.75rem;
  margin: 5px 5px 9px 5px;
  padding: 15px 0;
  position: relative;
}
```

Not bad! As Figure 6.2 shows, we're well on our way to the desired appearance. This will also be the appearance shown to IE8 and below except for the font styling, which we'll be adding in Chapter 9.

![](img/2b138c20966528ff3745bbe6412f8a7f_174_0.png)

Figure 6.2. The basic appearance of our ad link, which will be seen by older browsers

IE6 lacks support for the adjacent sibling selector—so if you really need to provide support to that browser, you can add an id or class to the HTML and select it that way.

This presentation is fine and should be acceptable—there's no need for web pages to look identical in all browsers. Users with Internet Explorer 9 and older will be unaware that they're missing anything. But we can still provide treats to better browsers. Let's go ahead and add a bit of polish.

## Rounded Corners: border-radius

The border-radius property lets you create rounded corners without the need for images or additional markup. To add rounded corners to our box, we simply add:
