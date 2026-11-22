# LISTING 11-2: Fixing data races by moving the parallel region

```
static void draw_task( void)
{
    // Start a parallel region
    #pragma omp parallel
    {
        // Each thread will have its own copy of these variables
        int ison = 1;
        unsigned int serial = 1;
        unsigned int mboxsize = sizeof(unsigned int)*(max_objectid() + 20);
        unsigned int *local_mbox = (unsigned int *) alloc(mboxsize);
        memset(local_mbox, 0, mboxsize);
        // Workshare the loops between the threads
        #pragma for( int y = starty; y < stopy; y++ ) (
        if ( ison ) {
            drawing_area drawing(startx, totaly- y, stopx-startx, 1);
            for ( int x = startx; x < stopx; x++ ) (
                color_t c = render_one_pixel (x, y, local_mbox, serial, startx,
                stopx, starty, stopy);
                drawing_put_pixel(c);
            }
            ison = (video->next_frame()? 1 : 0);
        }
        }
    }
    return;
}
```

After you recompile and rerun the application, the image should be completely clean. If you run a data sharing analysis again, you will still detect some issues. Those are mainly related to image display, and in practice are not relevant for the image generation, so they will not be resolved here.

# ACTIVITY 11-5: FIXING THE OPENMP DATA RACE

In this activity you fix the data races. On closer examination, however, the picture still has imperfections. Use steps 1–5 if you are using Windows, and steps 6–10 if you are using Linux.

# PDE-Windows

+   1. Open the build_with_openmp.cpp file and replace the draw_task function with the code in Listing 11-2.
+   2. Build the debug version from the menu Build ➤ Build build_with_openmp.