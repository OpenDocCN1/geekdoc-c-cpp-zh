What could be wrong with this statement? We just created a string out of a string, an integer value, a colon, and another integer value. We have used concatenation to build strings since Chapter 2. Numbers are converted to strings for output. What’s different about this statement? The C++ system automatically converts integers to strings for output, but there is no type cast from integers to strings anywhere except for output.

To create a string including integers, we could write it out to a file and then read it back in a string. This approach would work, but it would be extremely time consuming (disk access is more than a million times slower than memory access). Fortunately, the designers of the C++ language realized that there might be times when a conversion from integer to string would be useful. Thus they created a class called `stringstream`, which allows us to write values to a string as if we were writing them to a file. Because the data is not actually sent to a file but rather is kept in memory, the conversion is completed quickly.

We declare an object of class `ostrstream`, and use the insertion operator (`<<`) to send the integers to the object. To get them back as a string, we use the str member function of class `ostrstream`. Here is the corrected version of `GetTimeStr`, using an object of class `ostrstream`, followed by the output from the driver:

```
```cpp
#include <sstream>        // ostrstream
string Entry::TimeStr() const
// This function makes use of class sstream to create and return
// a string containing numeric values
{
   string outStr;
   ostrstream tempOut;    // Declare an ostrstream
   if (time.GetHours() < 10)
      tempOut << '0';
   tempOut << time.GetHours() << ':';
   if (time.GetMinutes() < 10)
      tempOut << '0';
   tempOut << time.GetMinutes() << ':';
   if (time.GetSeconds() < 10)
      tempOut << '0';
   tempOut << time.GetSeconds();
   outStr = tempOut.str();
   return outStr;
}
```
```

Once this function is inserted, the driver produces this output:

![](bbox=[0.06, 0.61, 0.85, 0.7])

+   - 12.7.1 What is composition? (p. 663)
+   - 12.7.2 Does C++ require a special language notation for composition? (p. 663)
+   - 12.7.3 What must we use to construct an object that is declared within another class that is dependent on information provided by the constructor of that class? (p. 655)
+   - 12.7.4 Which preprocessor directives are used to avoid multiple inclusion? (p. 666)