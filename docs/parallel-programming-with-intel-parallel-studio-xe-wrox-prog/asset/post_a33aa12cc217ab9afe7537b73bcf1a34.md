
- 3. Make sure the serialization button is not selected!
- 4. Click the data sharing analysis button.
- 5. Press F5 to start debugging the program. The program should stop at a data race (probably in the `render_one_pixel` at `serial++` function). Press F5 again.
- 6. In the Thread Data Sharing Events window, highlight the event and from the context menu select Add Filter ▶ To This Data Object.
- 7. Press F5. The program will ignore all events associated with the object identified in step 6, and will stop at the next data race.

### IDB-Linux

- 8. Rebuild the debug version (note the extra command):
  ```
  export CXXFLAGS="-debug parallel"
  make clean
  make build_openmp_debug
  ```
- 9. Launch the debugger:
  ```
  idb -args tachyon.with_openmp dat/balls.dat &
  ```
- 10. Make sure the serialization button is not selected.
- 11. Choose Parallel ▶ Enable Detection to enable data race detection.
- 12. Press F5 to start debugging the program. The program should stop at a data race (probably in the `render_one_pixel` at `serial++` function). Press F5 again.
- 13. In the Thread Data Sharing Events window, highlight the event and from the context menu select Add Filter ▶ To This Data Object.
- 14. Press F5. The program will ignore all events associated with the object identified in step 6, and will stop at the next data race.

## Fixing the Data Races

Having identified the data races, you now need to come up with a solution. Listing 11-2 gives one possibility. If you place the start of the parallel region using the `#pragma omp parallel` construct before the declaration of `ison`, `serial`, `mboxsize`, and `local_mbox`, each variable will become thread-local.

### LISTING 11-2: Fixing data races by moving the parallel region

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
    unsigned int * local_mbox = (unsigned int *) alloc(mboxsize);
    memset(local_mbox, 0, mboxsize);
    // Workshare the loops between the threads
    #pragma omp for
    for(int y = starty; y < stopy; y++) {
        if (ison) {
            drawing_area drawing(startx, totaly - y, stopx-startx, 1);
            for (int x = startx; x < stopx; x++) {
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

## ACTIVITY 11-5: FIXING THE OPENMP DATA RACE

In this activity you fix the data races. On closer examination, however, the picture still has imperfections. Use steps 1–5 if you are using Windows, and steps 6–10 if you are using Linux.

### PDE-Windows

- 1. Open the build_with_openmp.cpp file and replace the draw_task function with the code in Listing 11-2.
- 2. Build the debug version from the menu Build ▶ Build build_with_openmp.
- 3. Press Ctrl+F5 to run the program.
- 4. Compare the picture with the one in Activity 11-1. You should notice degradation in quality.
- 5. Use the PDE to see if any data races still exist. (See steps 2–5 of Activity 11-4.)

### IDB-Linux

- 6. Open the build_with_openmp.cpp file and replace the draw_task function with the code in Listing 11-2.
- 7. Build the debug version:
  ```
  export CXXFLAGS="-debug parallel"
  make build_openmp_debug
  ```
- 8. Run the program:
  ```
  ./tachyon.with_openmp dat/balls.dat
  ```
- 9. Compare the picture with the one in Activity 11-1. You should notice degradation in quality.
- 10. Use the Debugger to see if any data races still exist. (See steps 2–5 of Activity 11-4.)

Using the suppress filters presents a straightforward model of detecting and finding data races in the code. However, this mode has as a side effect: there will be a high performance penalty because every file is taking part in the data sharing detection. A more efficient way is to use focus filters.

## Using Focus Filters to Examine a Selected Portion of Code

When working with more complex examples, focusing on a specific region may be a more efficient way of working. In the suppression mode, data race detection is applied to every file that has been instrumented with the Intel compiler. This can lead to a large number of events being generated that have to be examined. If you are working on a large project written by several developers, you may want to focus on just the code that you have written. You can do this in the debugger by setting it to focus mode.

To enable focus mode, choose Use Filter Set (Focus) ▶ Focus in the Thread Data Sharing Events window (see Figure 11-13).

Before adding and creating any filters, you could modify the code example to fix some of the data races you are already aware of. In Listing 11-3, the serial and ison stack variables are declared to be firstprivate in the #pragma omp statement. By doing this, each thread gets its own initialized copy of those variables.

![](img/6cf231bd95f5ddb5207149d4a602ff55_359_0.png)

### FIGURE 11-13: Setting the filter mode to focus

### LISTING 11-3: Image generated by the Tachyon example

```
// This code fixes some of the data races but not all of them!
// WARNING: THERE ARE STILL SOME DATARACES IN HERE
static void draw_task( void )
{
    unsigned int serial = 1;
    int ison = 1;
    unsigned int mboxsize = sizeof(unsigned int)*(max_objectid() + 20);
    unsigned int * local_mbox = (unsigned int *) alloca(mboxsize);
    memset(local_mbox, 0, mboxsize);

    // Each thread has its own initialized copy of serial and ison
    #pragma omp parallel for firstprivate(serial, ison)
    for(int y = starty; y < stopy; y++) {
        if(ison) {
            drawing_area drawing(startx, totaly - y, stopx-startx, 1);
            for(int x = startx; x < stopx; x++) {
                color_t c = render_one_pixel( x, y, local_mbox, serial,
                    startx, stopx, starty, stopy);
                drawing.put_pixel(c);
            }
            ison = video->next_frame();
        }
    }
    return;
}
```

Note that running the program now produces a near perfect image. However, if you enlarge the image, you will see that some pixels still have the wrong color, as shown in Figure 11-14.

![](img/6cf231bd95f5ddb5207149d4a602ff55_360_0.png)

### FIGURE 11-14: A close examination shows some pixels are wrong

### Creating the Filters

Before running the data sharing analysis, you have to define the region that you are interested in. For the purpose of this exercise, the local_mbox stack variable was not declared to be firstprivate, so all the threads are still sharing it. Any half-decent programmer would have already fixed this by now, but it was ignored; so, a data sharing error still exists.

Before inserting any kind of filter, you should identify the chain of functions that make use of local_mbox. The variable is first used in the render_one_pixel function, which, in turn, passes a reference to the trace, intersect_object, and grid_intersect functions.

To insert a filter:

- 1. Right-click the Thread Data Sharing Filters window and select New Code Range Filter.
- 2. Specify the function (,,build_with_openmp.exe)function_name.

After doing this for each of the trace, intersect_object, grid_intersect, and render_one_pixel functions, the window will look similar to Figure 11-15.

![](img/6cf231bd95f5ddb5207149d4a602ff55_360_1.png)

### FIGURE 11-15: The Thread Data Sharing Filters window

When the filters are first created, their state will be marked as pending. Once you start a debug session, the state of the filters will change to active.

After enabling the data-race analysis and debugging, the first problem detected is in the grid_intersect function in grid.cpp. The variable ry->mbox is originally derived from the previously mentioned local_mbox stack variable:
