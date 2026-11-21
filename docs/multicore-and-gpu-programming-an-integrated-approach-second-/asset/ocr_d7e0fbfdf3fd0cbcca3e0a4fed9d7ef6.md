+   - the boundaries of the complex plane where calculation is to take place as defined by the upper left (upperX, upperY) and lower right (lowerX, lowerY) corners,

+   - the size of the image part to be calculated (pixelsX x pixelsY),

+   - the location of the image part in the “bigger” picture (imageX, imageY).

Lines 25–87, which are mostly unchanged from Listing 3.42, contain a class for calculating the pixel values that correspond to a work item. The only changes relate to the need to initialize the class from a work item structure, hence the change from a constructor to a method-based initialization. The init method, starting at line 58, also performs some basic memory management by allocating the memory required for holding the image part data (lines 65–68).

# Listing 5.38: A master-worker implementation of a Mandelbrot fractal set calculator.

```
```cpp
// File : mandelbrot/mandelbrot.cpp
// ...

#include "mpi.h"
#include <OImage>
#include <QImage>
using namespace std;

// ****************************************************************
// Communication tags
#define NULLRESULTTAG 0
#define RESULTTAG 1
#define WORKITEMTAG 2
#define ENDTAG 3

// ****************************************************************
struct WorkItem
{
    double upperX, upperY, lowerX, lowerY;
    int pixelsX, pixelsY, imageX, imageY;
};

// ****************************************************************
// Class for computing a fractal set part
class MandelCompute
{
private:
    double upperX, upperY, lowerX, lowerY;
    int pixelsX, pixelsY;

    static int MAXITER;
    int diverge (double cx, double cy);

public:
    unique_ptr<int[]> img=nullptr;

    void init (WorkItem *wi);
    void compute ();
};
```
```