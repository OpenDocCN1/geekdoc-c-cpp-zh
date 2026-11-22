```
LISTING 12-1: An example of using the Pause and Resume API

#include <stdio.h>
#define USE_API
#ifdef USE_API
#include "ittnotify.h"
#define ITT_PAUSE __itt_pause()
#define ITT_RESUME __itt_resume()
#else
#define ITT_PAUSE
#define ITT_RESUME
#endif
int LoopTwo()( int i;for ( i = 0 ; i < 10000000; i++);return i;)
int LoopOne(int i)
{
    i++;
    if ( i > 50)
        return i;
    for (int j = 0 ; j < 10000000; j++);
    return LoopOne(i);
}
int main(int argc, char * argv[])
{
    int a,b;
    ITT_PAUSE; // start paused
    a = LoopOne(0);
    printf("LoopOne Returns %d\\n",a);
    ITT_RESUME; // collect data
    b = LoopTwo();
    printf("LoopTwo Returns %d\\n",b);
    ITT_PAUSE; // pause data collection
    return a + b;
}
```

If you try to build this code, you must add libittnotify.lib, which you can find in the Amplifier\\lib32 or Amplifier\\lib64 folders. Use the lib64 version if you are building a 64-bit application; otherwise, use the lib32 version.

You can use the Pause and Resume API to reduce the amount of data you collect. Table 12-8 shows the total size of the data collected with and without the pause/resume.