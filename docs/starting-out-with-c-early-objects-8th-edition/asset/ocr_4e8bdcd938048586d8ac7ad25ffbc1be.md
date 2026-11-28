# Program 18-1

```
1 // This program illustrates the IntStack class.
2 #include "intstack.h"
3 #include <iostream>
4 using namespace std;
5 int main()
6 {
7    IntStack stack(5);
8    int values[] = {5, 10, 15, 20, 25};
9    int value;
10
11    cout << "Pushing...\n";
12    for (int k = 0; k < 5; k++)
13    {
14       cout << values[k] << "  ";
15       stack.push(values[k]);
16    }
17    cout << "\nPopping...\n";
18    while (!stack.isEmpty())
19    {
20       stack.pop(value);
21       cout << value << "  ";
22    }
23    cout << endl;
24    return 0;
25 }
```

# Program Output

```
Pushing...
5  10  15  20  25
Popping...
25  20  15  10  5
```

In Program 18-1, the constructor is called with the argument 5. This sets up the member variables, as shown in Figure 18-4. Since top is set to 0, the stack is empty.

# Figure 18-4

![](bbox=[0.3, 0.75, 0.7, 0.87])

Figure 18-5 shows the state of the member variables after the push function is called the first time (with 5 as its argument). The value of top is now 1.