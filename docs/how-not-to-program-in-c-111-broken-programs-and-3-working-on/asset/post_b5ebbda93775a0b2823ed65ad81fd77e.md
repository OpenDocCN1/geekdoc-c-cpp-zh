
```cpp
}
//
// Inc_index -- Increment an
// index with wrapping
void inc_index(int &index)
{
++index;
if(index == size)
{
// Wrap
index = 0;
}
}

// Create a queue of the given size
queue(const int _size):
in_index(0), out_index(0), size(_size)
{
data = new int[size];
}

// Destructor
~queue(void) {}

// Copy constructor
queue(const queue &other):
in_index(other.in_index),
out_index(other.out_index),
size(other.size)
{
data = new int[size];
copy_me(other);
}
// Assignment operator
queue & operator = (const queue &other)
{
copy_me(other);
return (*this);
};

// Put an item on the queue
void put(
// Value to Put on the queue
const int value
)
{
data[in_index] = value;
inc_index(in_index);
}
// Return first element from the queue
int get(void)
{
    // Value to return
    int value = data[out_index];

    inc_index(out_index);
    return (value);
};

int main()
{
    // Queue to play around with
    queue a_queue(30);

    // Loop counter for playing with the queue
    int i;

    for (i = 0; i < 30; ++i)
        a_queue.put(i);

    // Create a new queue, same as the current one
    queue save_queue(20);
    save_queue = a_queue;

    std::cout << "Value is " <<
        a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    std::cout << "Value is " <<
    a_queue.get() << std::endl;

    return (0);
}
```

## Program 86: Lack of Self-Awareness

The following program is designed to test out our simple array. Yet there's a problem that causes the program to fail in an unexpected way.

```cpp
1 /***********************************************************************
2 * array_test -- Test the use of the array class*
3 ************************************************************************/
4 #include <iostream>
5
6 /***********************************************************************
7 * array -- Classic variable length array class.*
8 *
9 * Member functions:
10 * operator [] -- Return an item
11 * in the array.
12 ************************************************************************/
13 class array {
14 protected:
15 // Size of the array
16 int size;
17
18 // The array data itself
19 int *data;
20 public:
21 // Constructor.
22 // Set the size of the array
23 // and create data
24 array(const int i_size):
25 size(i_size),
26 data(new int[size])
27 {
28 // Clear the data
29 memset(data, '\0',
30 size * sizeof(data[0]));
31 }
32 // Destructor -- Return data to the heap
33 virtual ~array(void)
34 {
35 delete []data;
36 data = NULL;
37 }
38 // Copy constructor.
39 // Delete the old data and copy
40     array(const array &old_array)
41     {
42         delete []data;
43         data = new int[old_array.size];
44
45         memcpy(data, old_array.data,
46                 size * sizeof(data[0]));
47     }
48     // operator =.
49     // Delete the old data and copy
50     array & operator = (
51             const array &old_array)
52     {
53         delete []data;
54         data = new int[old_array.size];
55
56         memcpy(data, old_array.data,
57                 size * sizeof(data[0]));
58         return (*this);
59     }
60     public:
61     // Get a reference to an item in the array
62     int &operator [](const unsigned int item)
63     {
64         return data[item];
65     }
66 };
67
68 /**********************************************************************
69  * three_more_elements --
70  *      Copy from_array to to_array and
71  *      put on three more elements.
72 ************************************************************************/
73 void three_more_elements(
74     // Original array
75     array to_array,
76
77     // New array with modifications
78     const array &from_array
79 )
80 {
81     to_array = from_array;
82     to_array[10] = 1;
83     to_array[11] = 3;
84     to_array[11] = 5;
85 }
86 int main()
87 {
array an_array(30); // Simple test array
an_array[2] = 2; // Put in an element
// Put on a few more
three_more_elements(an_array, an_array);
return(0);
}
```

(Next Hint 8. Answer 75.)

A programmer at IBM's Yorktown Heights Research Center had a problem. When he was sitting down, everything went fine. When he stood up, the computer failed. Now this problem was interesting in that it was completely repeatable. When he stood up, the machine always failed, and when he sat down it always worked. Nothing flaky about this problem.

The people in the computer office were baffled. After all, how could the computer know when the guy was standing or sitting? All sorts of theories were floated, such as static electricity, magnetic fields, and even acts of a playful God.

The most likely theory was that there was something loose under the carpet. It was a nice theory, but unfortunately it didn't fit the facts. Loose wires tend to cause intermittent problems, but this was 100 percent reproducible.

Finally a sharp-eyed engineer noticed something. When the programmer sat down, he touch typed. When he stood up, he used the hunt and peck method. A careful examination of the keyboard revealed that two of the keys had been reversed. This didn't matter when the fellow sat down and touch-typed. But when he rose and used the hunt-and-peck method, he was misled by the reversed keys and input the wrong data.

When the key caps were switched, the problem went away.

## Program 87: Exceptional Exception

This stack class is designed to be more robust and throws an exception if anything goes wrong with the stack. Yet the test program still aborts and dumps core. Why?

```cpp
1 /**********************************************************************
2 * stack_test -- Yet another testing of a
3 * stack class.
4 ************************************************************************/
5 #include <iostream>
6
7 /**********************************************************************
8 * problem -- Class to hold a "problem". Used
9 * for exception throwing and catching.
10 *
11 * Holds a single string which describes the
12 * error.
13 ************************************************************************/
14 class problem
15 {
16 public:
17 // The reason for the exception
18 char *what;
19
20 // Constructor.
21 // Create stack with messages.
22 problem(char *_what):what(_what) {}
23 };
24
25 // Max data we put in a stack
26 // (private to the stack class)
27 const int MAX_DATA = 100;
28 /**********************************************************************
29 * stack -- Classic stack.
30 *
31 * Member functions:
32 * push -- Push an item on the stack.
33 * pop -- Remove an item from the stack.
34 *
35 * Exceptions:
36 * Pushing too much data on a stack or
37 * removing data from an empty stack
38 * causes an exception of the "problem"
39 * class to be thrown.
40 *
41 * Also if you don't empty a stack
42 * before you're finished, an exception
43 * is thrown.
44 ************************************************************************/
45 class stack {
46 private:
47 // The stack's data
48 int data[MAX_DATA];
49 // Number of elements
50 // currently in the stack
51 int count;
52
53 public:
54 // Constructor
55 stack(void) : count(0) {};
56
57 // Destructor -- Check for non
58 ~stack(void)
59 {
60 if (count != 0)
61 {
62 throw(
63 problem("Stack not empty"));
64 }
65 }
66
67 // Push an item on the stack
68 void push(
69 const int what // Item to store
70 )
71 {
72 data[count] = what;
73 ++count;
74 }
75
76 // Remove an item from the stack
77 int pop(void)
78 {
79 if (count == 0)
80 throw(
81 problem("Stack underflow"));
82 --count;
83 return (data[count]);
84 }
85 };
86
87 /**********************************************************************
88  * push_three -- Push three items onto a stack    *
89  *                                                *
90  * Exceptions:                                    *
91  *   If i3 is less than zero, a "problem"           *
92  *   class exception is thrown.                     *
93  ****************************************************/
94  static void push_three(
95      const int i1,      // First value to push
96      const int i2,      // Second value to push
97      const int i3       // Third value to push
98  )
99  {
100     // Stack on which to push things
101     stack a_stack;
102
103     a_stack.push(i1);
104     a_stack.push(i2);
105     a_stack.push(i3);
106
107     if (i3 < 0)
108         throw (problem("Bad data"));
109 }
110
111 int main(void)
112 {
113     try {
114         push_three(1, 3, -5);
115     } catch (problem &info) {
116
117         std::cout << "Exception caught: " <<
118             info.what << std::endl;
119
120         exit(8);
121     } catch (...) {
122
123         std::cout <<
124             "Caught strange exception " <<
125             std::endl;
126
127         exit(9);
128     }
129     std::cout << "Normal exit" << std::endl;
130     return (0);
131 }
```
