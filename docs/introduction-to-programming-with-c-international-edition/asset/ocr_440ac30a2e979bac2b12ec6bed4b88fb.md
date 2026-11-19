```
15 {
16     cout << "Exception: " << ex.what() << endl;
17 }
18
19     return 0;
20 }
```

Output from VC++
Exception: Bad Dynamic_cast!

Dynamic casting was introduced in Section 15.10, "Casting: static_cast versus dynamic_cast." In line 12, a reference of a `Rectangle` object is cast to a `Circle` reference type, which is illegal, and a `bad_cast` exception is thrown. The exception is caught in the `catch` block in line 14.

Listing 16.8 shows an example of throwing and handling an `invalid_argument` exception.

# LISTING 16.8 InvalidArgumentExceptionDemo.cpp

```
1 #include <iostream>
2 #include <stdexcept>
3
4 using namespace std;
5
6 double getArea(double radius)
7 {
8     if (radius < 0)
9         throw invalid_argument("Radius cannot be negative");
10
11    return radius * radius * 3.14159;
12 }
13
14 int main()
15 {
16     // Prompt the user to enter radius
17     cout << "Enter radius: ";
18     double radius;
19     cin >> radius;
20
21     try
22     {
23         double result = getArea(radius);
24         cout << "The area is " << result << endl;
25     }
26     catch (exception& ex)
27     {
28         cout << ex.what() << endl;
29     }
30
31     cout << "Execution continues ..." << endl;
32
33     return 0;
34 }
```

Enter radius: 5 [Enter]
The area is 78.5397
Execution continues ...