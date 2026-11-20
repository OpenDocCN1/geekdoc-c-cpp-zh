
## A REAL PARALLEL PROBLEM

To explore the practicalities of parallel processing, and to see the advantages, we need a computation that is chunky enough to warrant parallel processing. We also need something we can use to explore some of the pitfalls and problems that can arise with parallel operations.

The problem I have chosen does not involve a lot of code but does involve doing some calculations with complex numbers. In case you have never heard of complex numbers or maybe you did know something about them at one time but have since forgotten, I'll first give you a brief explanation of what they are and how operations on them work — just enough to understand what the calculations are about. Then we will get into the code. Take my word for it: it's not difficult, and the results are interesting.

A complex number is a number of the form a + bi, where i is the square root of -1. Thus, 1 + 2i and 0.5 - 1.2i are examples of complex numbers. The a is referred to as the real part of the complex number, and the b that is multiplied by i is referred to as the imaginary part. Complex numbers are often represented in the complex plane, as Figure 13-1 illustrates.

![](img/285328c3dc38864544b261ce1963585c_891_0.png)

To add two complex numbers, you just add the real parts and the imaginary parts separately to get the real and imaginary parts for the result. Thus, adding 1 + 2i and 0.5 - 1.2i produces (1 + 0.5) + (2 - 1.2)i, so the result is 1.5 + 0.8i.

Multiplying two complex numbers a + bi and c + di works like this:

```
ac + adi + bci + bdi^2
```

Remembering that i is the square root of -1, so i^2 is -1, you can expand the expression above to:

```
ac + adi + bci - bd
```

Thus, the final result is the complex number:

```
(ac - bd) + (ad + bc)i
```

Multiplying the two example numbers that I introduced at the beginning will therefore result in the number (0.5 + 2.4) + (-1.2 + 1.0)i, which is 2.9 - 0.2i. Multiplying a number a + bi by itself results in

```
(a^2 - b^2) + 2abi
```

Now let's consider what the problem is about. The Mandelbrot set is a very interesting region of the complex plane that is defined by iterating the equation:

```
Z_{n+1} = Z_n^2 + c where Z_0 = c
```

for all points c over an area of the complex plane. By iterating, I mean that for any point c in the complex plane, you set Z_0 to c and use the equation to calculate Z_1 as c^2 + c. You then use Z_1 to calculate Z_2, using the equation, then Z_2 to calculate Z_3, and so on, repeating the operation for some large number of iterations. So how does this tell you which points are in the Mandelbrot set? If the distance from the origin (shown in Figure 13-1) of any Z_n exceeds 2, then continuing the iterations will result in the point moving further and further away from the origin towards infinity, so you don't need to iterate it further. All points that escape like this are not in the Mandelbrot set. Any point that does not diverge in this way after a given large number of iterations belongs to the Mandelbrot set. Any point that starts out more than a distance 2 from the origin will not belong to the Mandelbrot set, so this gives us an idea of the area in the complex plane in which to look.

Here's a function that iterates the equation for the Mandelbrot set:

```
size_t IteratePoint(double zReal, double zImaginary, double cReal, double cImaginary)
{
    double zReal2(0.0), zImaginary2(0.0); // z components squared
    size_t n(0);
    for ( ; n < MaxIterations ; ++n)      // Iterate equation Zn = Zn-1**2 + K
    {                                     // for Mandelbrot K = c and Z0 = c
        zReal2 = zReal*zReal;
        zImaginary2 = zImaginary*zImaginary;
        if(zReal2 + zImaginary2 > 4)      // If distance from origin > 2, point will
            break;                        // go to infinity so we are done
        // Calculate next Z value
        zImaginary = 2*zReal*zImaginary + cImaginary;
        zReal = zReal2 - zImaginary2 + cReal;
    }
    return n;
}
```

The `IteratePoint()` function iterates the equation \(Z_{n+1}=Z_n^2+c\) with the starting point, \(Z=0\), specified by the first two parameters and the complex constant \(c\), specified by the last two parameters. `MaxIterations` is the maximum number of times to plug z back into the equation, and it needs to be defined as a global constant. The `for` loop calculates a new z, and if its distance from the origin is greater than 2, the loop is terminated and the current value of n is returned. The `if` expression actually compares the square of the distance from the origin to 4, to avoid having to execute the computationally expensive square root function. If the loop ends normally, then n will have the value `MaxIterations`, and this value will be returned.

So, maybe the `for` loop in the `IteratePoint()` function is a candidate for parallel operations? No, I'm afraid not. Each loop iteration requires the z from the previous iteration to be available, so this is essentially a serial operation. However, there are other possibilities. To figure out the extent of the Mandelbrot set, we will have to call this function for every point in a region of the complex plane. In that context, we will have lots of potential for parallel computation.

In order to visualize the Mandelbrot set, we will display it as an image in the client area of a window; we will treat the pixels in the client area as though they are points in the complex plane. This implies that we will need a loop to test every pixel in the client area to see whether it’s in the Mandelbrot set. In broad terms, the loop will look like this:

```
for(int y = 0 ; y < imageHeight ; ++y)       // Iterate over image rows
{
    for(int x = 0 ; x < imageWidth ; ++x)    // Iterate over pixels in a row
    {
        // Iterate current point x+yi...
    }
    // Display the yth row...
}
```

Each pixel in the image will correspond to a particular point in a region of the complex plane. The pixel coordinates run from 0 to `imageWidth` along a row and from 0 to `imageHeight` down the y-axis of the client area. We need to map the pixels’ coordinates to the area of the complex plane we are interested in. A good region to explore to find the Mandelbrot set is the area containing real parts — which will be the x-axis in the window — from -2.1 to +2.1 and the area containing imaginary parts — the y-axis in the window — from -1.3 to +1.3. However, the client area of a window may not have the same aspect ratio as this, so ideally, we should make sure to map the pixels to the complex plane so that we maintain the same scale on both axes. This will prevent the shape of the Mandelbrot set from being squashed or elongated. To do this, we can calculate factors to convert from pixel coordinates to the complex plane as follows:

```
// Client area axes
const double realMin(-2.1);       // Minimum real value
const double imaginaryMin(-1.3);  // Minimum imaginary value
const double imaginaryMax(+1.3);  // Maximum imaginary value
// Set maximum real so axes are the same scale
double realMax=realMin+(imaginaryMax-imaginaryMin)*imageWidth/imageHeight);
// Get scale factors to convert pixel coordinates
double realScale((realMax-realMin)/(imageWidth-1));
double imaginaryScale((imaginaryMax-imaginaryMin)/(imageHeight-1));
```

The realMax value is the maximum real value, and this is calculated so that the real and imaginary axes have the same scale. The realScale and imaginaryScale variables hold factors that we can use to multiply the x and y pixel coordinates, respectively, to convert them to complex plane values.

Let's put a working program together.

### TRY IT OUT Displaying the Mandelbrot Set

You are going to create a Windows API program to do this. Create a new Win32 Application project with the default application settings, which will be for a Windows application. I called this Ex13_02A. When the project has been created, change the value for the Character Set project property to Not Set, because we haven't been using Unicode. Rather than accept the default settings for the window that is to be created, modify the call to CreateWindow() in the InitInstance() function to:

```
hWnd = CreateWindow(szWindowClass, szTitle, WS_OVERLAPPEDWINDOW,
                        100, 100, 800, 600, NULL, NULL, hInstance, NULL);
```

The window will now be located at position 100,100, and its size will be 800x600. If you have a large screen with lots of pixels, by all means change the window size to suit your display. Remember, though, that the more pixels there are in the window, the longer it will take to execute the program.

Note that I use NULL for a null pointer in this example, and in the other examples in this chapter, just for consistency with the code that is generated automatically. Elsewhere in the book, I use the new language keyword, nullptr.

Now add the following definition at global scope:

```
const size_t MaxIterations(8000); // Maximum iterations before infinity
```

The appropriate value for MaxIterations depends on how finely the complex plane is represented. The more detail you can display, the higher this value needs to be. The value here is much higher than is necessary for the typical client area, but I set it this way so the elapsed time to compute the Mandelbrot set will be a significant number of seconds.

Next, you can add three global function prototypes, following the existing prototypes at the beginning of the source file:

```
size_t IteratePoint(double zReal, double zImaginary, double cReal, double cImaginary); // Selects a pixel color based on n
COLORREF Color(int n); // Draws the Mandelbrot set
void DrawSet(HWND hWnd);
```

You can now add the definition for the IteratePoint() function to the end of the source file, exactly as it appears in the previous section.
