that program.

Make certain that you understand the hierarchy of function calls in the preceding program: The main() function calls dateUpdate(), which in turn calls numberOfDays(), which itself calls the function isLeapYear().

# A Structure for Storing the Time

Suppose you have the need to store values inside a program that represents various times expressed as hours, minutes, and seconds. Because you have seen how useful our date structure has been in helping you to logically group the day, month, and year, it seems only natural to use a structure that you could call appropriately enough, time, to group the hours, minutes, and seconds. The structure definition is straightforward enough, as follows:

```
struct time
{
    int  hour;
    int  minutes;
    int  seconds;
};
```

Most computer installations choose to express the time in terms of a 24-hour clock, known as military time. This representation avoids the hassle of having to qualify a time with a.m. or p.m. The hour begins with 0 at 12 midnight and increases by 1 until it reaches 23, which represents 11:00 p.m. So, for example, 4:30 means 4:30 a.m., whereas 16:30 represents 4:30 p.m.; and 12:00 represents noon, whereas 00:01 represents 1 minute after midnight.

Virtually all computers have a clock inside in the system that is always running. This clock is used for such diversified purposes as informing the user of the current time, causing certain events to occur or programs to be executed at specific times, or recording the time that a particular event occurs. One or more computer programs are usually associated with the clock. One of these programs might be executed every second, for example, to update the current time that is stored somewhere in the computer's memory.

Suppose you want to mimic the function of the program described previously—namely, to develop a program that updates the time by one second. If you think about this for a second (pun intentional), you realize that this problem is quite analogous to the problem of updating the date by one day.

Just as finding the next day had some special requirements, so does the process of updating the time. In particular, these special cases must be handled:

+   1. If the number of seconds reaches 60, the seconds must be reset to 0 and the minutes increased by 1.

+   2. If the number of minutes reaches 60, the minutes must be reset to 0 and the hour increased by 1.