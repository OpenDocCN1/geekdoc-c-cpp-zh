
![](img/285328c3dc38864544b261ce1963585c_905_0.png)

FIGURE 13-3

This is more than 3 seconds faster than the serial computation on my computer. Keep in mind that other programs running on your computer may have a significant effect on the timings. As well as various operating system services, your virus scanner may be executing in the background, for instance, so don't expect the execution times measured by our example to be necessarily consistent on different occasions. You will find the various stages of development of this example in the code download for the book as Ex13_02A, Ex13_02B, and Ex13_02C.

So, what about the parallel_for algorithm that I spent so much time discussing earlier in this chapter? Can we apply this to speed up the Mandelbrot set calculation, bearing in mind that the calculation consists almost entirely of for loops? Well, we could make the inner loop parallel by creating a new memDC for every image row, but it would be nice to make the outer loop parallel. However, the BitBlt() function call that has to be in the outer loop cannot be executed in parallel because it writes to a DC. This really prevents us from using parallel_for for the outer loop. However, with a little more help from the PPL, maybe we can crack it.

## CRITICAL SECTIONS

A critical section is a contiguous sequence of statements that cannot be executed by more than one task at any given time. As you saw with the last example, concurrent execution of code that updates a device context can cause problems because a device context is not designed to be used in this way. Critical sections can arise in other contexts, too.

The PPL defines the `critical_section` class that you can use to identify sequences of statements that must not be executed in parallel.

## Using critical_section Objects

There is only one constructor for the `critical_section` class, so creating an object is very simple:

```
Concurrency::critical_section cs;
```

This creates the object `cs`. A `critical_section` object is a *mutex*. The name mutex is a contraction of mutual exclusion object. A mutex allows multiple threads of execution to access a given resource, but only one at a time. It provides a mechanism for the thread to lock the resource that is currently using. All other threads then must wait until the resource is unlocked before another thread can access it.

## Locking and Unlocking a Section of Code

Once you have created a `critical_section` object, you can apply a lock to a section of code by calling the `lock()` member function as follows:

```
cs.lock(); // Lock the statements that follow
```

The statements that follow this call to the `lock()` member function can be executed by only one thread at a time. All other threads are excluded until the `unlock()` method for the mutex is called, like this:

```
cs.lock(); // Lock the statements that follow
// Code that must be single threaded. . .
cs.unlock(); // Release the lock
```

Once the `unlock()` method for the `critical_section` object has been called, another thread of execution may apply a lock to the code section and execute it.

If a task calls `lock()` for a `critical_section` object, and the code is already being executed by another task, the call to `lock()` will block. In other words, execution of the task trying to lock the code section cannot continue. In many situations this may be inconvenient. It can be the case that there are several different code sections controlled by other mutexes, and if another section is not locked, you could execute that section. In situations where you don't want the call to lock a section of code to block because there are other things you can do, you can use the `try_lock()` member function:

```
if(cs.try_lock())
{
// Code that must be single threaded . . .
cs.unlock(); // Release the lock
}
else
// Do something else. . .
```

The `try_lock()` function does not block if a lock cannot be obtained, but returns a `bool` value that is true if a lock is obtained, and `false` otherwise.

I think we have enough additional capability to get over the problems in applying the parallel_for loop to the Mandelbrot set computation.

## TRY IT OUT Using the parallel_for for the Mandelbrot Set

You can just amend the previous example by replacing the DrawSetParallel() function with a new version. In the code download, this example will be Ex13_03.

The simplest approach to applying the parallel_for algorithm is to replace the outer loop in the original DrawSet() function, and then lock the code sections that must not execute concurrently. We will still need to rearrange some of the code though to allow parallel loop operations. Here's the code:

![](img/285328c3dc38864544b261ce1963585c_907_0.png)

```
void DrawSetParallel(HWND hWnd)
{
    HDC hdc(GetDC(hWnd));    // Get device context
    // Get client area dimensions, which will be the image size
    RECT rect;
    GetClientRect(hWnd, &rect);
    int imageHeight(rect.bottom);
    int imageWidth(rect.right);
    // Client area axes
    const double realMin(-2.1);    // Minimum real value
    double imaginaryMin(-1.3);    // Minimum imaginary value
    double imaginaryMax(+1.3);    // Maximum imaginary value
    // Set maximum real so axes are the same scale
    double realMax(realMin+(imaginaryMax-imaginaryMin)*imageWidth/imageHeight);
    // Set scale factors to convert pixel coordinates
    double realScale((realMax-realMin)/(imageWidth-1));
    double imaginaryScale((imaginaryMax-imaginaryMin)/(imageHeight-1));
    Concurrency::critical_section cs;
    Concurrency::parallel_for(0, imageHeight, [&](int y) // Iterate parallel over image rows
    {
    cs.lock();    // Lock for access to the client DC
    // Create bitmap for one row of pixels in image
    HDC memDC = CreateCompatibleDC(hdc);    // Get device context to draw pixels
    HBITMAP bmp = CreateCompatibleBitmap(hdc, imageWidth, 1); // We are done with hdc here so unlock
    cs.unlock();    // Select bitmap into memDC
    HGDIOBJ oldBmp = SelectObject(memDC, bmp);
    double cReal(0.0), cImaginary(0.0);    // Stores c components
    double zReal(0.0), zImaginary(0.0);    // Stores z components
    zImaginary = cImaginary = imaginaryMax - y*imaginaryScale;
    for(int x = 0 ; x < imageWidth ; ++x)    // Iterate over pixels in a row
    {
    zReal = cReal = realMin + x*realScale;
    // Set current pixel color based on n
    SetPixel(memDC, x, 0, Color(IteratePoint(zReal, zImaginary, cReal, cImaginary)));
cs.lock(); // Lock for writing to hdc
// Transfer pixel row to client area context
BitBlt(hdc, 0, y, imageWidth, 1, memDC, 0, 0, SRCCOPY);
cs.unlock(); // Release the lock
SelectObject(memDC, oldBmp); // Delete bitmap
DeleteObject(mem); // and our working DC
});
ReleaseDC(hWnd, hdc); // Release the client DC
}
```

When you substitute this function for the function of the same name in the previous example, you are ready to go. Executing the version that uses the parallel_for algorithm, you'll be able to see the non-sequential nature of the operation, with various rows in the image being displayed at different times. On my computer, it seemed to be slightly faster than the version using the parallel_invoke algorithm.

## THE COMBINABLE CLASS TEMPLATE

The combinable class template is designed to help you with shared resources that can be segmented into thread-local variables and combined after the computation is complete. It offers advantages over using a mutex, like a critical_section object, in that you don't have to lock the shared resources and cause threads to wait. The way it works is that a combinable object can create duplicates of a shared resource, one for each thread that is to be executed in parallel. Each thread uses its own independent copy of the original shared resource. The only prerequisite is that you must be able to specify an operation that will combine the duplicates to form a single resource, once the parallel operation is complete. A very simple example of where combinable can help is a variable that is shared in a loop to accumulate a total. Consider the following fragment:

```
std::array<double, 100> values;
double sum(0.0);
for(size_t i = 0 ; i<values.size() ; ++i)
{
    values[i] = (i+1)*(i+1);
}
std::cout << "Total = " << sum << std::endl;
```

You cannot make this loop parallel without doing something about sum because it is accessed and updated on each iteration. Allowing concurrent threads to do this is likely to corrupt the value of the result. Here's how the combinable class can help you execute the loop in parallel:

```
Concurrency::combinable<double> sums;
Concurrency::parallel_for(static_cast<size_t>(0) , values.size() ,
```
