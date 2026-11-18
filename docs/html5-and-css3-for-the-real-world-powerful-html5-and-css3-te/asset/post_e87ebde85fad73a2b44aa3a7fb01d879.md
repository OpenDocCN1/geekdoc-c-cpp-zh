
## Chapter 8

## CSS3 Transforms and Transitions

Our page is fairly static. Actually, it’s completely static. In Chapter 4 we learned a little about how to alter a form’s appearance based on its state with the :invalid and :valid pseudo-classes. But what about really moving things around? What about changing the appearance of elements, such as rotating or skewing them?

For years, the only way to display text on an angle was to use an image of text created in an image-editing program and the only way to animate was to change positioning with JavaScript. This is far from ideal. Enter CSS3: without a line of JavaScript or a single JPEG, you can tilt, scale, move, and even flip your elements with ease.

Let’s see how it’s done.

## Transforms

The CSS3 transform property lets you translate, rotate, scale, and/or skew any element on the page. While some of these effects were possible using previously existing CSS features (such as translating with relative and absolute positioning), CSS3 gives you unprecedented control over many more aspects of the element’s appearance.

We can manipulate an element's appearance using **transform functions**. The value of the transform property is one or more transform functions (separated by spaces) that will be applied in the order they're provided. In this book, we'll cover all the two-dimensional transform functions. All modern browsers, starting with IE10 and Android 3, also support the transformation of elements in 3D space, but 3D transforms are beyond the scope of this book.

To illustrate how transforms work, we'll be working on another advertisement block from _The HTML5 Herald_, shown in Figure 8.1.

![](img/2b138c20966528ff3745bbe6412f8a7f_212_0.png)

Figure 8.1. This block will serve to illustrate CSS3 transforms

### Translation

Translation functions allow you to move elements left, right, up, or down. These functions are similar to the behavior of `position: relative`; when declaring top and left, moving elements up and down or left and right along the x and y axes. When you employ a translation function, you're moving elements without impacting the flow of the document. Unlike `position: relative`, which allows you to position an element either against its current position or against a parent or other ancestor, a translated element can only be moved relative to its current position.

The `translate(x,y)` function moves an element x from the left, and y from the top:

```
transform: translate(45px, -45px);
```

> ### Transforms and Older Browsers
> 
> Transforms require vendor prefixing for IE9, Android up to 4.4.3, iOS8, and Blackberry 10. To make the aforementioned code work in IE9 and older mobile WebKit browsers, you would include the following:

```
-webkit-transform: translate(45px, -45px); /* iOS8, Android
<= 4.4.3, BB10 */
-ms-transform: translate(45px, -45px); /* IE 9 only */
transform: translate(45px, -45px);
```

If you only want to move an element vertically or horizontally, you can use the translateX or translateY functions respectively. To move 45px to the right along the x axis, include:

```
transform: translateX(45px);
```

To move up along the y axis by 30px, include:

```
transform: translateY(-30px);
```

For our ad, we want to move the word “dukes” over to the right when the user hovers over it, as if it had been punched by our mustachioed pugilist. In the markup, we have:

```
<h1>Put your <span>dukes</span> up, sire!</h1>
```

Let’s apply the style whenever the user hovers over the h1. This will make the effect more likely to be stumbled across than if it was only triggered by hovering over the span itself:

```
.ad-ad2 h1:hover span {
    color: #494848;
    transform: translateX(40px);
}
```

Wait—this doesn’t work. What gives?

Transforms don’t work on inline elements. But that’s easy enough to fix. We’ll just add display: inline-block; to our span:

```
.ad-ad2 h1 span {
 font-size: 30px;
 color: #999999;
 display: inline-block;
}
```

The result is shown in Figure 8.2.

![](img/2b138c20966528ff3745bbe6412f8a7f_214_0.png)

Figure 8.2. The result of our translate transform

It's nice, but we can still do better! Let's look at how we can scale our text to make it bigger as well.

### Scaling

The scale(x,y) function scales an element by the defined factors horizontally then vertically. If only one value is provided, it will be used for both the x and y values, growing or shrinking your element or pseudo-element while maintaining the original aspect ratio. For example, scale(1) would leave the element the same size, scale(2) would double its proportions, scale(0.5) would halve them, and so on. Providing different values will distort the element, as you'd expect:

```
transform: scale(1.5, 0.25);
```

As with translate, you can also use the scaleX(x) or scaleY(y) functions. These functions will scale only the horizontal dimensions or only the vertical dimensions respectively.

A scaled element will grow outwards from or shrink inwards towards its center; in other words, the element's center will stay in the same place as its dimensions change. To change this default behavior, you can include the transform-origin property, which we'll be covering a bit later.

Let's add a scale transform to our span:

```
.ad-ad2 h1:hover span {
    color: #484848;
    transform: translateX(40px) scale(1.5);
}
```

Note that you shouldn't declare a new transform: because of the cascade, a second transform would override the first. To declare multiple transformations, provide a space-separated list of transform functions. We simply add our scale to the end of that space-separated list.

It's also worth remembering that scaling, like translation, has no impact on the document flow. This means that if you scale inline-block elements, text around it will fail to accommodate it with reflowing. Figure 8.3 shows an example of how this might be a problem. In cases where this is an issue, you may consider adjusting the element's height, width, or font-size instead of using a scale() transform. Changing those properties will alter the space allocated to the element by the browser, but will also cause a reflow, recalculating the elements in the document to re-rendering part or all of the page. Transforming does not cause a reflow.

![](img/2b138c20966528ff3745bbe6412f8a7f_215_0.png)

Figure 8.3. Using the scale function on inline text can have unwanted results

In our example, however, we want the text to pop out of the ad without reflowing the surrounding text, so the scale does exactly what we need it to do. Figure 8.4 shows what our hover state looks like with the scale added to the existing translation.

![](img/2b138c20966528ff3745bbe6412f8a7f_216_0.png)

Figure 8.4. Our ad now has plenty of pop

It's looking good, but there's still more to add.

### Rotation

The rotate() function rotates an element around the point of origin by a specified angle value. As with scale, by default the point of origin is the element’s center. Generally, angles are declared in degrees, with positive degrees moving clockwise and negative moving counterclockwise. In addition to degrees, values can be provided in grads, radians, or turns, but we’ll just be sticking with degrees.

Let's add a rotate transform to our “dukes”:

```
.ad-ad2 h1:hover span {
    color: #484848;
    transform: rotate(10deg) translateX(40px) scale(1.5);
}
```

We're rotating our span by ten degrees clockwise—adding to the effect of text that’s just been dealt a powerful uppercut. We are declaring the rotation before the translate so that it’s applied first—remember that transforms are applied in the order provided. In this case, the span will be rotated 10 degrees, and then moved 40px along the rotated x axis.

The final transformed text is shown in Figure 8.5.

![](img/2b138c20966528ff3745bbe6412f8a7f_217_0.png)

Figure 8.5. Our text has now been translated, scaled, and rotated—that’s quite a punch!

There’s one more type of transform we’re yet to visit. It won’t be used on The HTML5 Herald, but let’s take a look anyway.

### Skew

The skew(x,y) function specifies a skew along the x and y axes. As you’d expect, the x specifies the skew on the x axis, and the y specifies the skew on the y axis. If the second parameter is omitted, the skew will only occur on the x axis:

```
transform: skew(15deg, 4deg);
```

Applying these styles to a heading, for example, results in the skew shown in Figure 8.6.

![](img/2b138c20966528ff3745bbe6412f8a7f_217_1.png)

Figure 8.6. Some text with a skew transform applied

As with translate and scale, there are axis-specific versions of the skew transform: skewX() and skewY().

### Changing the Origin of the Transform

As we hinted at earlier, you can control the origin from which your transforms are applied. This is done using the transform-origin property. It has the same syntax as the background-position property, and defaults to the center of the object (so that scales and rotations will be around the center of the box by default).
