```
::QueryPerformanceCounter(&start);
::SetThreadAffinityMask(::GetCurrentThread(), oldmask); // Restore original
}
// Stop the timer and return elapsed time in seconds
double StopTimer(void)
{
// Set thread to use processor 0
DWORD_PTR oldmask = ::SetThreadAffinityMask(::GetCurrentThread(),0);
::QueryPerformanceCounter(&stop);
::SetThreadAffinityMask(::GetCurrentThread(), oldmask); // Restore original
return ((stop.QuadPart - start.QuadPart) * frequency);
}
private:
LARGE_INTEGER start; // Stores start time
LARGE_INTEGER stop; // Stores stop time
double frequency; // Time for one clock tick in seconds
});
```

A high-resolution timer has a frequency — the clock tick rate per second — that can vary from one processor to another, so to use a timer, you must find out what the frequency is. The ::QueryPerformanceFrequency() function does this, and stores the result in the LARGE_INTEGER variable you pass as the argument. You call this function in the GetFrequency() member function that is called by the class constructor to initialize the frequency member of the class. The frequency member stores the time in seconds, between one clock tick and the next, as a value of type double; this is calculated as the reciprocal of the timer frequency. The LARGE_INTEGER type is an 8-byte union that is defined in Windows.h. It combines two structs as members, which I won't go into, because we won't be using them, plus a QuadPart member that is a signed 64-bit integer.

Once you have created a HRTimer object, you start the timer by calling its StartTimer() function. The start time is returned by the ::QueryPerformanceCounter() function and stored in the start member. The call to ::SetThreadAffinityMask(), before getting the start time, is to ensure the call is executed on a specific processor, processor 0. The StopTimer() member function that records the stop time and returns the elapsed time will execute on the same processor. This is to remove the possibility of problems arising from these calls executing on different processors.

To stop the timer, call StopTimer() for the timer object. This function computes the elapsed time from when you called StartTimer() by taking the difference between the two values (QuadPart, which treats the stop and start values as 64-bit signed integers) and multiplying by the frequency member. This will result in the elapsed time in seconds being returned as a value of type double.

To use an HRTimer object in Ex13_02.cpp, first add an #include directive for HRTimer.h to the source file. Then you can create a timer object at global scope by adding the following statement to the other global definitions in the file:

```
HRTimer timer; // Timer object to calculate processor time
```

You'll add the code to use the timer after you have added a status bar to the application window.