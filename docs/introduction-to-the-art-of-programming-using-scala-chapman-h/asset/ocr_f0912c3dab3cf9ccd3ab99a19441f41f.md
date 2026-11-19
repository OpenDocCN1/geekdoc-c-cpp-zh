![](bbox=[0.105, 0.075, 0.895, 0.605])

FIGURE 21.3: This is a screen capture of the drawing program with a Mandelbrot image drawn using the default values from the code.

for loop in the draw method. There is not a call to par in the inner loop based on the assumption that whole columns make a fairly good level at which to break things up for threads. To get this into a drawing you need to add the following line into the addTo method in Drawing.

```
("Mandelbrot", ()) => new DrawMandelbrot(parent),
```

Once you have done this you can run the program and add a Mandelbrot set. The result should look like figure 21.3.

While the parallelism of this code is not remarkably interesting, there is another part of this code that is worth taking a look at. This is the first Drawable type that we have written with a number of different user adjustable properties. To be specific, there are seven different properties for this. They all have a very similar style to them. The original version of this code had a much longer propertiesPanel method that contained seven different versions of the code that makes a BorderPanel with a Label and a TextField. The seven