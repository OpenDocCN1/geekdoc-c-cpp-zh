```
18 {
19     if (aList == NULL)
20     {
21         cout << aList->value << " ";
22         displayList(aList->next);
23     }
24 }
25 //************************************************************ *
26 /* Adds a value at the end of a list *
27 //************************************************************
28 NumberList2::ListNode *NumberList2::add(ListNode *aList, double value)
29 {
30     if (aList == NULL)
31         return new ListNode(value);
32     else
33     {
34         // Add the value to the end of the tail
35         aList->next = add(aList->next, value);
36         return aList;
37     }
38 }
39 
40 NumberList2::ListNode *NumberList2::remove(ListNode *aList, double value)
41 {
42     if (aList == NULL) return NULL;
43     // The list is not empty
44 
45     // See if value is first on the list
46     // If so, delete the value and return the tail
47     if (aList->value == value)
48     {
49         ListNode *tail = aList->next;
50         delete aList;
51         return tail;
52     }
53     else
54     {
55         // value is not the first on the list
56         // Return the list with the value removed
57         // from the tail of the list
58         aList->next = remove(aList->next, value);
59         return aList;
60     }
61 }
62 
63 NumberList2::~NumberList2()
64 {
65     ListNode *ptr = head;
66     while (ptr != NULL)
```