```
Given the code fragment
TimeOfDay startTime(8, 30, 0);
ExtTime endTime(10, 45, 0, CST);
Print(startTime);
Print(endTime);
```

The compiler lets us pass either a TimeOfDay object or an ExtTime object to the Print function. Unfortunately, the output is not what we would like. When endTime is printed, the time zone CST is missing from the output. Let's see why.

# The Slicing Problem

Our Print function uses passing by value for the parameter time. Passing by value sends a copy of the argument to the parameter. Whenever you pass an object of a derived class to an object of its base class using the pass by value technique, only the data members they have in common are copied. Recall that a derived class is often “larger” than its base class—that is, it contains additional data members. For example, a TimeOfDay object has three data members (hours, minutes, and seconds), but an ExtTime object has four data members (hours, minutes, seconds, and zone). When the larger object is copied to the smaller parameter using pass by value, the extra data members are discarded or “sliced off.” This situation is called the slicing problem (see FIGURE 15.7).

![](bbox=[0.25, 0.48, 0.9, 0.9])

FIGURE 15.7 The Slicing Problem Resulting from Passing by Value