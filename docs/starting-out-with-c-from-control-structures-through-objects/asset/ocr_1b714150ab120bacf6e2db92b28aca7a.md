```
44 //**********************************************************************
45 // Copy constructor
46 //**********************************************************************
47
48 template <class T>
49 Stack<T>::Stack(const Stack &obj)
50 {
51 // Create the stack array.
52 if (obj.stackSize > 0)
53 stackArray = new T[obj.stackSize];
54 else
55 stackArray = NULL;
56
57 // Copy the stackSize attribute.
58 stackSize = obj.stackSize;
59
60 // Copy the stack contents.
61 for (int count = 0; count < stackSize; count++)
62 stackArray[count] = obj.stackArray[count];
63
64 // Set the top of the stack.
65 top = obj.top;
66 }
67
68 //**********************************************************************
69 // Destructor
70 //**********************************************************************
71
72 template <class T>
73 Stack<T>::~Stack()
74 {
75 if (stackSize > 0)
76 delete [] stackArray;
77 }
78
79 //**********************************************************************
80 // Member function push pushes the argument onto
81 // the stack.
82 //**********************************************************************
83
84 template <class T>
85 void Stack<T>::push(T item)
86 {
87 if (isFull())
88 {
89 cout << "The stack is full.\n";
90 }
91 else
92 {
93 top++;
94 stackArray[top] = item;
95 }
96 }
97
```