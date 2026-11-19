You can use this function to obtain the current time, and then compute the current second, minute, and hour as follows:

+   1. Obtain the total seconds since midnight, January 1, 1970, in `totalSeconds` by invoking `time(0)` (e.g., 1203183086 seconds).
+   2. Compute the current second from `totalSeconds % 60` (e.g., 1203183086 seconds % 60 = 26, which is the current second).
+   3. Obtain the total minutes `totalMinutes` by dividing `totalSeconds` by 60 (e.g., 1203183086 seconds / 60 = 20053051 minutes).
+   4. Compute the current minute from `totalMinutes % 60` (e.g., 20053051 minutes % 60 = 31, which is the current minute).
+   5. Obtain the total hours `totalHours` by dividing `totalMinutes` by 60 (e.g., 20053051 minutes / 60 = 334217 hours).
+   6. Compute the current hour from `totalHours % 24` (e.g., 334217 hours % 24 = 17, which is the current hour).

Listing 2.9 shows the complete program followed by a sample run.

# Listing 2.9 ShowCurrentTime.cpp

```
#include <iostream>
#include <ctime>
using namespace std;

int main()
{
   // Obtain the total seconds since the midnight, Jan 1, 1970
   int totalSeconds = time(0);

   // Compute the current second in the minute in the hour
   int currentSecond = totalSeconds % 60;

   // Obtain the total minutes
   int totalMinutes = totalSeconds / 60;

   // Compute the current minute in the hour
   int currentMinute = totalMinutes % 60;

   // Obtain the total hours
   int totalHours = totalMinutes / 60;

   // Compute the current hour
   int currentHour = totalHours % 24;

   // Display results
   cout << "Current time is " << currentHour << ":"
        << currentMinute << ":" << currentSecond
        << " GMT" << endl;

   return 0;
}
```

![](bbox=[0.26, 0.88, 0.9, 0.92])