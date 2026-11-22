```
#include<iostream>
using namespace std;
int main()
{
    const int NUM_VALS = 7;
    int nums[NUM_VALS] = {7, 2, 5, 6, 4, 1, 3};
    int x;
    cout << "At start: ";
    for (x = 0; x < NUM_VALS; ++x)
        cout << nums[x] << " ";
    cout << endl;
    sort(nums, nums + 7);
    cout << "At end: ";
    for (x = 0; x < NUM_VALS; ++x)
        cout << nums[x] << " ";
    cout << endl;
    return 0;
}
```

Figure 14-33 A main() function that uses sort()

![](bbox=[0.02, 0.475, 0.42, 0.575])

Figure 14-34 Output of program in Figure 14-33

The output produced by the recursive sorting program is not remarkable; you can achieve the same results with many other types of sorts that do not involve recursion. Sorts that are written nonrecursively also are easier to understand and debug. However, this sorting function works very well and executes much more quickly than most other sorting methods. This sorting method is an example of a useful form of recursion that programmers sometimes employ.

+   **TWO TRUTHS AND A LIE: USING A RECURSIVE FUNCTION TO SORT A LIST**
+   
+   1. You can use a “divide and conquer” technique known as a quick sort or pivot sort to sort a list of items recursively.
+   2. The output produced by a recursive sorting program is remarkable, unlike any you can achieve with simpler sorting techniques.
+   3. Sorts that are written nonrecursively also are easier to understand and debug than those that are written using recursion.
+   
+   *This false statement is #2. The output produced by a recursive sorting program is not remarkable; you can achieve the same results with many other types of sorts that do not involve recursion.*