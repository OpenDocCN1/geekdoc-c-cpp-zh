# Analysis

Listing 24.6 inserts sample integers into a priority queue, as shown in Lines 9 through 12, and then erases the element on the top/front by using pop(), as shown in Line 18. The output indicates that the element of greatest value is available at the top of the queue. Usage of priority_queue::pop() therefore effectively deletes the element that evaluates to having the greatest value among all elements in the container, which is also exposed as the value at the top, via the method top() in Line 17. Given that you have not supplied a prioritization predicate, the queue has automatically resorted to sorting elements in descending order (with the highest value at the top). Listing 24.7 demonstrates the instantiation of a priority queue with std::greater<int> as the predicate. This predicate results in the queue evaluating the smallest number as the element with the greatest value, which is then available at the front of the priority queue.

# Input

# Listing 24.7 Instantiating a Priority Queue That Holds the Smallest Value at the Top

```
0: #include <queue>
1: #include <iostream>
2: #include <functional>
3: int main()
4: {
5:     using namespace std;
6:
7:     // Define a priority_queue object with greater<int> as predicate
8:     priority_queue <int, vector<int>, greater<int>> numsInPrioQ;
9:     cout << "Inserting {10, 5, -1, 20} into the priority queue" << endl;
10:    numsInPrioQ.push(10);
11:    numsInPrioQ.push(5);
12:    numsInPrioQ.push(-1);
13:    numsInPrioQ.push(20);
14:
15:    cout << "Deleting " << numsInPrioQ.size() << " elements" << endl;
16:    while(!numsInPrioQ.empty())
17:    {
18:        cout << "Deleting topmost element " << numsInPrioQ.top() << endl;
19:        numsInPrioQ.pop();
20:    }
21:
22:    return 0;
23: }
24: 
```

# Output