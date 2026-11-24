```
class TimeOfDay
{
public:
    // Constructors
    TimeOfDay();
    TimeOfDay(int initHours, int initMinutes, int initSeconds);
    // Knowledge responsibilities
    TimeOfDay Increment() const;
    int GetHours() const;
    // Post: Returns hours
    int GetMinutes() const;
    // Post: Returns minutes
    int GetSeconds() const;
    // Post: Returns seconds
    bool Equal(TimeOfDay otherTimeOfDay) const;
    bool LessThan(TimeOfDay otherTimeOfDay) const;
private:
    int hours;
    int minutes;
    int seconds;
};
```

Here is the part of the implementation file for class **TimeOfDay** that implements the new functions:

```
#include TimeOfDay.h
using namespace std;
...
int TimeOfDay::GetHours() const
{
    return hours;
}
int TimeOfDay::GetMinutes() const
{
    return minutes;
}
int TimeOfDay::GetSeconds() const
{
    return seconds;
}
```

MAY WE INTRODUCE John von Neumann