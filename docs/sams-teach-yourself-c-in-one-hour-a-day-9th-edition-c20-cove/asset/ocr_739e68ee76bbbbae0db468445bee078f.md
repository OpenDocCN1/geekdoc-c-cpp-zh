# A Lambda Expression for a Unary Function

A simple lambda version of the unary operator(Type) function that takes one parameter would be the following:

```
[ ] (Type paramName) ( // lambda expression code; )
```

Note that you can pass the parameter by reference if you so wish:

```
[ ](Type& paramName) ( // lambda expression code here; )
```

Use Listing 22.1 to study the usage of a lambda function in displaying the contents of a Standard Template Library (STL) container using the algorithm for_each().

# Input

# Listing 22.1 Displaying Elements in a Container via the Algorithm for_each()Invoked with a Lambda Expression Instead of a Function Object

```
0: #include <algorithm>
1: #include <iostream>
2: #include <vector>
3: #include <list>
4: using namespace std;
5:
6: int main()
7: {
8:   vector<int> numsInVec{ 101, -4, 500, 21, 42, -1 };
9:   cout << "Display elements in a vector using a lambda: " << endl;
10:
11:   // Display the array of integers
12:   for_each(numsInVec.cbegin(), // Start of range
13:            numsInVec.cend(),   // End of range
14:            [](const int& element) (cout << element << ' '); ); // lar
15:
16:   cout << endl;
17:
18:   list<char> charsInList{ 'a', 'h', 'z', 'k', 'l' };
19:   cout << "Display elements in a list using a lambda: " << endl;
20:
21:   // Display the list of characters
22:   for_each(charsInList.cbegin(), // Start of range
23:            charsInList.cend(),   // End of range
24:            [](auto& element) (cout << element << ' '); ); // lambda
25:
26:   return 0;
27: }
```