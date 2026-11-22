# ACTIVITY 15-2: PREPARING THE ARBB ENVIRONMENT

In this activity you prepare the parallel version of the track-fitting program.

Make sure you have installed ArBB on your computer. At the time of writing, ArBB is available as a separate product, downloadable from www.intel.com/go/arbb/.

# Copying Files and Modifying the Makefile

+   1. Copy the contents of serial_track_fit into a new folder.

+   2. Into the new folder, copy the arbb_classes.h and parallel_KF.cpp files from the ArBB_track_fit folder.

+   3. Edit Makefile-WIN32 (in your new folder):

+   Add the following lines to the top of the file, making sure that the path ARBB_ROOT points to the place where you installed ArBB:

```
ARBB_ROOT = c:\PROGRA~2\Intel\arbb\Beta5-1
ARBB_INCS= "$(ARBB_ROOT)/include"
ARBB_LIBS="$ (ARBB_ROOT) /lib$(TARGET_ARCH) "
```

+   Change the following lines:

```
EXE=serial:$(TARGET_ARCH).exe
serial_build: driver.obj main.obj ReadFiles.obj serial_KF.obj
$(CPP) /o $(EXE) $** winmm.lib
to:
EXE=parallel-$(TARGET_ARCH).exe
build: driver.obj main.obj ReadFiles.obj parallel_KF.obj
$(CPP) /o $(EXE) $** /link /LIBPATH:$(ARBB_LIBS) arbb.lib
```

+   Save your changes.

# Modifying main.cpp

The driver function name should be modified to fitTracksArBB. The scoped_timer function is used to measure the time duration within its scope — hence, the reason for the extra braces. This eliminates a pair of includes but requires the new include for the ArBB libraries.

+   4. Edit main.cpp:

+   Add an extra include:

```
#include <limits> // for data limits
#include "arbb.hpp" // to access the ArBB libraries
#include "fit_util.h" // a set of constants
```

+   Comment out the following include:

```
// #include <mmsystem.h> // for timeGetTime() function
```