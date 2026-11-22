```
extern float zr[maxi][maxj], zi[maxi][maxj];
extern float zcolor[maxi][maxj]);

void Mandelbrot ();
void WriteMandelbrot ();
#endif
```

# code snippet Chapter6\\mandelbrot.h

# ppm.cpp

```
#include <fstream>
#include "mandelbrot.h".

// write to a PPM file.
void WriteMandelbrot ()
{
    std::ofstream ppm_file("default.ppm");
    ppm_file << "P6 " << maxi << " " << maxj << " " << 255 << std::endl;

    unsigned char red, green, blue; // BLUE - did minimal work
    for (int i0; i<maxi; i++) {
        for (int j0; j<maxj; j++) {
            float color = (float)zcolor[i][j] ;
            float temp = color;
            if (color >= .999999)
            {
                red = 255 ; green = 255; blue = 255;
            }
            else
            {
                red = 0 ; green = 0; blue = 0;
            }
            // write to PPM file
            ppm_file << red << green << blue;
        }
    }
}
```

# code snippet Chapter6\\ppm.cpp

# wtime.c

```
#ifdef _WIN32
#include <windows.h>
double wtime()
{
    LARGE_INTEGER ticks;
    LARGE_INTEGER frequency;
    QueryPerformanceCounter(&ticks);
    QueryPerformanceFrequency(&frequency);
    return (double)(ticks.QuadPart/(double)frequency.QuadPart);
}
```