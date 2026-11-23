Like the `int()` function, the ability to use the `float()` function to convert a `String` value into the `float` value it resembles will prove to be very useful later in this chapter when we learn how to `input` `float` values.

# Using the `float()` Function: Dividing Two `int` Variables Accurately

Start a new program by selecting File > New. Save this program as Ratio.

![](bbox=[0.435, 0.215, 0.565, 0.27])

As was mentioned previously, the `float` function can be particularly useful when we are trying to avoid difficulties that may be produced by integer division. For example, the ratio of the width to the height of an image is sometimes known as its aspect ratio. Many movie screens in the United States have an aspect ratio of 1.85:1, meaning that the width of the screen is 1.85 times the height of the screen. We can create a canvas with this aspect ratio by writing:

```
size(185, 100);
```

When we run this program, we see the following canvas rendered:

![](bbox=[0.355, 0.49, 0.645, 0.59])

Let's calculate the aspect ratio of the canvas. First, we'll use Processing's `width` and `height` variables to display the canvas size.

```
size(185, 100);
println("width: " + width);
println("height: " + height);
```

We'll also need a `float` variable to store the aspect ratio:

```
size(185, 100);
println("width: " + width);
println("height: " + height);
float ratio;
```