# DISPLAY 13.23 Implementation of the Queue Class (part 2 of 3)

```
20 Queue ::~Queue()
21 <The definition of the destructor is Self-Test Exercise 13.>
23
24 //Uses cstddef:
25 bool Queue::empty() const
26 {
27 return (back == NULL); //front == NULL would also work
28 }
29
30 //Uses cstddef:
31 void Queue::add(char item)
32 {
33 if (empty())
34 {
35 front = new QueueNode;
36 front->data = item;
37 front->link = NULL;
38 back = front;
39 }
40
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
62
63 QueueNodePtr discard;
64 discard = front;
65 front = front->link;
```