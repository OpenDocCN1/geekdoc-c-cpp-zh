| Sr. No | Description |
| :--- | :--- |
| 6 | Passing Pointers to Functions
Passing an argument by reference or by address allows the called function to modify the supplied argument in the calling code. |
| 7 | Returning Pointer from Functions
A function in C++ can return a pointer to a local variable, a static variable, or dynamically allocated memory. |

# DATE AND TIME

The C++ standard library lacks a suitable data type, therefore it inherits the structures and methods for handling dates and times from C. To access date and time-related functions and structures in your C++ application, you must include the ctime> header file.

The four time-related types are clock_t, time_t, size_t, and tm. To express the system time and date as an integer, use the clock_t, size_t, and time_t types.

# Example:

```
struct tm {
   int tm_sec;
   int tm_min;
   int tm_hour;
   int tm_mday;
   int tm_mon;
   int tm_year;
   int tm_wday;
   int tm_yday;
};
```

| Sr. No | Function |
| :--- | :--- |
| 1 | time_t time(time_t *time);
This returns the system's current calendar time as a number of seconds since January 1, 1970. If the system does not have any time, a value of 1 is returned. |
| 2 | char *ctime(const time_t *time);
This function produces a string of the form day month year hours:minutes:seconds year\n\0. |