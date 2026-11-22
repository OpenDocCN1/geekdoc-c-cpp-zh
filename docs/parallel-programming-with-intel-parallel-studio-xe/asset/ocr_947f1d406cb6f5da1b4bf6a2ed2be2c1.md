```
Elapsed = (int) (timeGetTime() - StartTime);
// get minimum time so far
Timing = std::min(Timing, Elapsed);
}
```

![](bbox=[0.1, 0.2, 0.56, 0.48])

FIGURE 15-16: Configuration of the serial benchmark program

The T1 parameter is a pointer to an array that holds the track information; the c1 parameter points to the covariance matrix; and the nT and nS parameters are used to store the number of tracks and stations, respectively.

Listing 15-6 shows the driver.cpp file, which contains the driver function fitTracks, which is called from main(). The Kalman filter track fitter fit( i, T[i], C[i] ) is applied to each track in turn. This is then repeated 100 times to get an overall average performance. Once this has been carried out, the state and covariance data matrices for each track are extrapolated back to their start. In this hands-on, the most significant code edits will be made in driver.cpp.

# LISTING 15-6: The serial version of driver.cpp

```
#include <math.h>
#include "fit_util.h"    // set of constants
#include "classes.h"     // Main Kalman filter classes
typedef float ftype;     // set ftype to be single precision data
using namespace std;
extern FieldRegion magField;
extern Stations vStations;
extern Tracks vTracks;
```