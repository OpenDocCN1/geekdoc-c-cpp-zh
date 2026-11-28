```
Contents of Length2.cpp
1 #include "Length2.h"
2
3 //********************************************************
4 // Operator double converts Length to a double *
5 //********************************************************
6 Length::operator double() const
7 {
8    return len_inches / 12 + (len_inches %12) / 12.0;
9 }
10
11 //********************************************************
12 // Overloaded stream insertion operator << *
13 //********************************************************
14 ostream operator<<(ostream& out, Length a)
15 {
16    out << a.getFeet() << " feet, " << a.getInches() << " inches";
17    return out;
18 }
```

# Program 11-15

```
1 // This program demonstrates the type conversion operators for
2 // the Length class.
3 #include "Length2.h"
4
5 #include <iostream>
6 #include <string>
7 using namespace std;
8
9 int main()
10 {
11    Length distance(0);
12    double feet;
13    int inches;
14    distance.setLength(4, 6);
15    cout << "The Length object is " << distance << "." << endl;
16
17    // Convert and print
18    feet = distance;
19    inches = distance;
20    cout << "The Length object measures " << feet << " feet." << endl;
21    cout << "The Length object measures " << inches << " inches."
22    << endl;
23    return 0;
24 }
```

# Program Output

The Length object is 4 feet, 6 inches.
The Length object measures 4.5 feet.
The Length object measures 54 inches.