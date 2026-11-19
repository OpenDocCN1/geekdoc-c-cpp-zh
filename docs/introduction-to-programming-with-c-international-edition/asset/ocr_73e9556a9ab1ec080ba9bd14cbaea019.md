# LISTING 6.16 IncrementWithPassByReference.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 void increment(int& n)
5 {
6     ++n;
7     cout << "n inside the function is " << n << endl;
8     cout << "n inside the function is " << n << endl;
9 }
10
11 int main()
12 {
13     int x = 1;
14     cout << "Before the call, x is " << x << endl;
15     increment(x);
16     cout << "After the call, x is " << x << endl;
17
18     return 0;
19 }
```

increment n

invoke increment

![](bbox=[0.2, 0.39, 0.9, 0.45])

Invoking increment(x) in line 14 passes the reference of variable x to the reference variable n in the increment function. Now n and x are the same, as shown in the output. Incrementing n in the function (line 6) is the same as incrementing x. So, before the function is invoked, x is 1, and afterward, x becomes 2.

Pass-by-value and pass-by-reference are two ways of passing arguments to the parameters of a function. Pass-by-value passes the value to an independent variable and pass-by-reference shares the same variable. Semantically pass-by-reference can be described as pass-by-sharing.

pass-by-sharing
VideoNote
Pass-by-reference

Now you can use reference parameters to implement a correct swap function, as shown in Listing 6.17.

# LISTING 6.17 SwapByReference.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 // Swap two variables
5 void swap(int& n1, int& n2)
6 {
7     cout << "\tInside the swap function" << endl;
8     cout << "\tBefore swapping n1 is " << n1 <<
9     " n2 is " << n2 << endl;
10
11    // Swap n1 with n2
12    int temp = n1;
13    n1 = n2;
14    n2 = temp;
15
16    cout << "\tAfter swapping n1 is " << n1 <<
17    " n2 is " << n2 << endl;
18 }
```

reference variables

swap