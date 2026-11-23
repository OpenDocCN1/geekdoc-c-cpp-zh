# DISPLAY 13.23 Implementation of the Queue Class (part 2 of 3)

```
20
21 Queue::Queue()
22 <The definition of the destructor is Self-Test Exercise 13.>
23
24
25 //Uses cstddef:
26 bool Queue::empty() const
27 {
28 return (back == NULL); //front == NULL would also work
29 }
30
31 //Uses cstddef:
32 void Queue::add(char item)
33 {
34 if (empty())
35 {
36 front = new QueueNode;
37 front->data = item;
38 front->link = NULL;
39 back = front;
40 }
41 else
42 {
43 QueueNodePtr temp_ptr;
44 temp_ptr = new QueueNode;
45 temp_ptr->data = item;
46 temp_ptr->link = NULL;
47 back->link = temp_ptr;
48 back = temp_ptr;
49 }
50 }
51
52 //Uses cstdlib and iostream:
53 char Queue::remove()
54 {
55 if (empty())
56 {
57 cout << "Error: Removing an item from an empty queue.\n";
58 exit(1);
59 }
60
61 char result = front->data;
62 QueueNodePtr discard;
63 discard = front;
64 front = front->link;
65
```