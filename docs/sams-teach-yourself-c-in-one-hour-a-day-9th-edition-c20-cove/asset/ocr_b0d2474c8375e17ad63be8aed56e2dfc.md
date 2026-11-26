If you want to remove an element at the top, you can use the function `pop()` to do so:

```
numsInStack.pop(); // pop: removes topmost element
```

Listing 24.2 demonstrates inserting elements in a stack using `push()` and removing elements using `pop()`.

# Input

# Listing 24.2 Working with a Stack of Integers

```
0: #include <stack>
1: #include <iostream>
2: 
3: int main()
4: {
5:     using namespace std;
6:     stack<int> numsInStack;
7:     // push: insert values at top of the stack
8:     cout << "Pushing (25, 10, -1, 5) on stack in that order:\n";
9:     numsInStack.push(25);
10:    numsInStack.push(10);
11:    numsInStack.push(-1);
12:    numsInStack.push(5);
13:    
14:    cout << "Stack contains " << numsInStack.size() << " elements\n";
15:    while(numsInStack.size() != 0)
16:    {
17:        cout << "Popping topmost element: " << numsInStack.top() << endl
18:        numsInStack.pop(); // pop: removes topmost element
19:    }
20:    
21:    if(numsInStack.empty()) // true: due to previous pop()s
22:        cout << "Popping all elements empties stack!\n";
23:    
24:    return 0;
25: }
```

# Output

Pushing (25, 10, -1, 5) on stack in that order:
Stack contains 4 elements
Popping topmost element: 5
Popping topmost element: -1