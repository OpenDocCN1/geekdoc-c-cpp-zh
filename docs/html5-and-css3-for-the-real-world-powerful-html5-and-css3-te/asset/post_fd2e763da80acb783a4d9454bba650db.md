
Let's say that you were transforming a circle. Because the default `transform-origin` is the center of the circle, applying a `rotate()` transform to a circle would have no visible effect—a circle rotated 90 degrees still looks exactly as it did before being rotated. An ellipse rotated 180 degrees around its center would also look the same as it did before being rotated upside down. However, if you gave your circle or ellipse a `transform-origin` of 10% 10% or top center, you would notice the rotation as Figure 8.7 illustrates.

![](img/2b138c20966528ff3745bbe6412f8a7f_218_0.png)

Figure 8.7 Rotating an ellipse is more noticeable if the `transform-origin` is set to something other than the default 50% 50%

Browser support for the `transform-origin` property is the same as for `transform`—prefixing being required when the `transform` property requires it:

```
transform-origin: 0 0;
```

## Choose Your Ordering Carefully

The order of `transform` functions does matter: if you rotate before translating, your translate direction will be on the rotated axis. The rightmost square in Figure 8.8 was translated then rotated with `transform: translateX(200px) rotate(135deg)`; The leftmost square was rotated first then translated along the newly rotated axis: `transform: rotate(135deg) translateX(200px);`

![](img/2b138c20966528ff3745bbe6412f8a7f_219_0.png)

Figure 8.8. The order of transform functions makes a difference

## Support for Internet Explorer 8 and Earlier

While CSS3 transforms are unsupported in IE before version 9, you can mimic these effects with other CSS properties, including filters. To mimic translation use position: relative, and top and left values:

```
.translate {
    position: relative;
    top: 200px;
    left: 200px;
}
```

You can also scale an element by altering its width and height, or changing the font-size. Remember, though, that while transformed elements still take up the space they did before being scaled, altering a width, height or font-size alters the space allocated for the element and can affect the layout.

You can use filters to rotate an element in older versions of Internet Explorer, but it's ugly and performs poorly:

```
.rotate {
transform: rotate(15deg);
filter: progid:DXImageTransform.Microsoft.Matrix(
sizingMethod='auto expand', M11=0.9659258262890683,
M12=-0.25881904510252074, M21=0.25881904510252074,
M22=0.9659258262890683);
-ms-filter: "progid:DXImageTransform.Microsoft.Matrix(
M11=0.9659258262890683, M12=-0.25881904510252074,
M21=0.25881904510252074, M22=0.9659258262890683,
sizingMethod='auto expand' ");
zoom: 1;
}
```

This filter's syntax isn't worth going into here. If you want to rotate an element in Internet Explorer, go to http://www.useragentman.com/IETransformsTranslator/ for cross-browser code for a given transform. Just edit the original transform expression; the older IE version will be updated accordingly. This page provides transform declarations that are outdated, but the IE filter is accurate.

## Transitions

Animation has certainly been possible for some time with JavaScript, but native CSS transitions generally require less client-side processing, so they'll usually appear smoother. On mobile devices with limited computing power, this can be a lifesaver.

As much fun as it's been to have a feature work in IE9, it's time to again leave that browser behind. IE10 and all other browsers support CSS transitions, and transitions are UI enhancements, and fail accessibly, so we need not worry about archaic IE browsers.

Transitions allow the values of CSS properties to change over time, essentially providing simple animations. For example, if a link changes color on hover, you can have it gradually fade from one color to the other instead of a sudden change. They're both transitions, but with the CSS transition property the color transition can be gradual. If the browser lacks support for transitions, the change will be immediate instead of gradual, which is fine and accessible.

We can animate any of the transforms we've just seen, so that our pages feel more dynamic.

CSS transitions are declared along with the regular styles on an element. Whenever the target properties change, the browser will apply the transition making the change gradual. Often the change will be due to different styles applied to a hover state; however, transitions will work equally well if the property in question is changed by adding a class, or otherwise using JavaScript to change state. This is significant: rather than writing out an animation in JavaScript, you can simply switch a property value and rely on the browser to do all the heavy lifting.

Here are the steps to create a simple transition using only CSS:

- 1. Declare the original state of the element in the default style declaration.
- 2. Declare the final state of your transitioned element; for example, a :hover state.
- 3. Include the transition functions in your default style declaration using the transition properties, including: `transition-property`, `transition-duration`, `transition-timing-function`, and `transition-delay`. We'll look at each of these and how they work shortly.

The important point to note is that the transition is declared in the default or originating state. The -webkit- vendor prefix is still needed for older mobile devices, including iOS6.1, BlackBerry10, Android 4.3 and UC Browser for Android. All other browsers, including IE10 and Android 4.4 browser support the unprefixed syntax.

This may be a lot to grasp, so let's go over the various transition properties. As we go, we'll apply a transition to the transforms we added to our ad in the last section, so that the word “dukes” moves smoothly into its new position when hovered.

### transition-property

The `transition-property` property defines the CSS properties of the element that should be transitioned, with `all` for all properties being the default.

Any property changing from one value to another for which you can find a valid midpoint can be transitioned. For example, in transitioning from a 1px red border to a 15px blue border, we transition the color and width of the border. The midpoint of 1px and 15px is obvious (8px), so we know that that is a transitionable property value. The midpoint between red and blue might not seem obvious, but the browser converts named colors to their numeric values, which have a midpoint. If the border-style were declared as changing from solid to dashed, that would not be a transitionable property as there is no midpoint between these key terms.

It is important to include a pre-state and a post-state. For example, to transition from rectangular corners to rounded corners, set the original state to border-radius: 0;

The exception to this “if there is a valid midpoint, it can be transitioned” rule is visibility: although there is no valid midpoint between the values visible and hidden, when transitioned, the value changes at the endpoint of the transition. The list of properties that can be animated is found at https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animated_properties.

You can provide any number of CSS properties to the transition-property declaration, separated by commas. Alternatively, you can use the keyword all to indicate that every supported property should be animated as it transitions.

In the case of our ad, we'll apply the transition to the transform property:

```
.ad-ad2 h1 span {
	transition-property: transform;
}
```

### Supporting Older Browsers

To support older WebKit browsers, you need to include the -webkit- prefix for all of your transition properties. You may also need to specify the -webkit- prefixed forms of properties. For example, you're unable to animate transform in a browser that only understands -webkit-transform:

```
.ad-ad2 h1 span {
	-webkit-transition-property: -webkit-transform;
	transition-property: transform;
}
```

Include the -webkit- prefix for all the transition properties, not just the transition-property property. There's no need to include -ms-transform; al-
