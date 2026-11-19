
```cpp
void save_file() {
    FILE *file_descriptor;
    struct contact *node;
    file_descriptor = fopen(file_name, "w");
    if(file_descriptor != NULL) {
        node = head;
        while(node != NULL) {
            fwrite(node->name, 30, 1, file_descriptor);
            fwrite(node->phone, 20, 1, file_descriptor);
            fwrite(node->email, 30, 1, file_descriptor);
            node = node->next;
        }
    }
    else {
        printf("\nERROR - Could not open file for saving data !\n");
        getchar();
        exit(-1);
    }
}
```

```cpp
struct contact* find_node(char *str, int *position) {
    struct contact *temp = head;
    while (temp != NULL) {
        if (strcmp(str, temp->name) == 0) {
            temp = temp->next;
            (*position)++;
        }
        else return temp;
    }
    return NULL;
}
```

```cpp
void display_node(struct contact *node, int index) {
    printf("\nRECORD %d:\n", index);
    printf("\t\tName:\t%s\n", node->name);
    printf("\t\tTelephone:\t%s\n", node->phone);
    printf("\t\tEmail Address:\t%s\n", node->email);
}
```

### 14. Follow the fantastic-four abstract approach to write a recursive function to find the largest number in a given array of integers.

### 15. In Section 2.7, an array is sorted by a simple recursive function. In step 3 of the fantastic-four abstract approach, the m is selected to be n - 1. Rewrite the sorting program, but select m to be n / 2 (merge sort). You can assume that the initial size n is a power of 2 to simplify the problem.

### 16. Fibonacci numbers are defined by

fib(n) = \begin{cases} 0 & n = 0 \\ 1 & n = 1 \\ fib(n-1) + fib(n-2) & n \ge 2 \end{cases}

Follow the fantastic-four abstract approach to implement the function in C.

- 16.1 Define the size-n problem.
- 16.2 Define the stopping conditions and the return values.
- 16.3 Define the size-m problem.
- 16.4 Explain how you construct the size-n solution from the size-m solutions.
- 16.5 Implement the function in C that can be used to compute Fibonacci numbers for the integer n \ge 0.
- 16.6 Write a main program that takes the input of n from the keyboard; call the recursive function, and then print the result.

### 17. The Ackermann function is defined recursively for two nonnegative integers s and t as follows:

A(s, t) = \begin{cases} t + 1, & \text{if } s = 0 \\ A(s - 1, 1), & \text{if } s > 0 \text{ and } t = 0 \\ A(s - 1, A(s, t - 1)), & \text{if } s > 0 \text{ and } t > 0 \end{cases}

- 17.1 Follow the fantastic-four abstract approach to implement the function in C. The function should take two integer numbers, m and n, and return the value of A(s, t), which is a long integer. Notice that the Ackerman function is a very rapidly growing function. Even values of 4 for m and n will yield an extremely large number, and thus using a long integer as the return value is necessary.
- 17.2 Write a main program that takes inputs of m and n from the keyboard; call the recursive function, and then print the result.

## Chapter 3 The Object-Oriented Programming Language, C++

We discussed C/C++ as an imperative programming language in Chapter 2. Although we mainly discussed C, we used the notion of C/C++. The reason is that C is part of C++, or C is the imperative part of C++. In this chapter, we study C++ as an object-oriented programming language, or we will focus on the object-oriented features of the language.

The main idea of object-oriented programming is to use abstract and extendable data types as the building blocks of programs. The principle behind the object-oriented paradigm consists of a number of programming concepts, including the following:

- **Abstract data type (class):** Encapsulates related information in a class. A class (type) is used to declare objects (variables) that consist of data and operations (functions). Access to data members can be accurately controlled through operations defined in the data type.
- **Inheritance:** Derives a new class (derived class) based on an existing class (base class). Inheritance allows us to reuse and extend the data structures and functions that we or others have defined.
- **Class hierarchy:** Links all related classes together using inheritance.
- **Late binding and polymorphism:** Support virtual functions that use late binding. Allow pointers to objects in the class hierarchy to move downward, and allow the same function call to bind to different implementations of the function.

In this chapter, we will describe the object-oriented features of C++. At the end of the chapter, you should:

- have a good understanding of the object-oriented programming paradigm;
- be able to define classes with data members (also called member variables) and member functions (also called methods) in C++;
- understand the differences and similarities between data types and classes;
- understand the memory allocation mechanism in programming languages and the three memory allocation mechanisms: static, stack, and dynamic memory;
- be able to apply major object-oriented concepts in program design, including inheritance, class hierarchy, polymorphism, dynamic memory allocation, and late binding.

The chapter is organized as follows. In Section 3.1, a complete example of a C++ program is presented. The program will be used and explained in the following sections. In Section 3.2, the composition and definition of classes are discussed. The static and dynamic memory allocation and deallocation are studied in Section 3.3. Section 3.4 discusses the main features of the object-oriented programming paradigm, including class inheritance, inheritance-based class hierarchy, polymorphic pointer, virtual functions, and late binding. In Section 3.5, C++ exceptions and exception handling are discussed.

### 3.1 A long program example: a queue and a priority queue written in C++

In this section, we present a complete C++ program that illustrates various features that we will discuss in the following sections:

- class definition;
- the in-class implementation of member functions and the out-class implementation of member functions using scope resolution operators;
- constructor and destructor;
- overloading of member functions;
- creation of stack and heap objects;
- access of class members using dot operator and pointer-to-member operators.

The following program is only explained through comments embedded in the program in this section. Different parts of the program will be further explained and studied in the following sections.

```cpp
#include <iostream>
using namespace std;
class Queue { // Class definition
private: // private members can only be accessed in the class
int queue_size;
protected: // protected members can be accessed in derived classes
int *buffer; // pointer to first element of array
int front; // used for removing an element from the queue
int rear; // used for adding an element into the queue
static int counter; // It must be initialized outside the class
public: // public members can be accessed by all functions
Queue(void) { // constructor with no parameters
front = 0;
rear = 0;
queue_size = 10;
buffer = new int[queue_size]; // create a heap object of array
if (buffer != NULL) counter++; // counting objects
}
Queue(int n) { // overloaded constructor with one parameter
front = 0;
rear = 0;
queue_size = n;
buffer = new int[queue_size]; // create a heap object of array
if (buffer != NULL) counter++; // counting objects
}
virtual ~Queue(void) { // destructor
delete buffer; // You must use "delete [] buffer;" if buffer points
buffer = NULL; // to an array of objects, instead of integers.
counter--; // decrement the # of objects
}
```

```cpp
void enqueue(int v) { // add an element at the end of the queue
if (rear < queue_size)
buffer[rear++] = v;
else
if (compact())
buffer[rear++] = v;
}
```

```cpp
int dequeue(void) { // return and remove the 1st element from the queue
if (front < rear)
return buffer[front++];
else {
    cout << "Error: Queue empty" << endl;
    return -1;
}
}
```

```cpp
private:
bool compact(void); // implementation outside class
};
int Queue::counter = 0;
// static class member of Queue is initialized here outside class
// End of the class definition
```

```cpp
class PriQueue : public Queue { //PriQueue is derived from Queue
public:
int getMax(void); // return and remove the max value from priority queue
PriQueue(int n) : Queue(n) {};
// base class constructor may not be inherited. It has to be explicitly
// called. PriQueue's constructor simply calls Queue's constructor;
~PriQueue() { // base class destructor may not be called or inherited. We must explicitly use delete.
delete buffer;
buffer = NULL;
counter--; // decrement the counter of objects
}
};
```

```cpp
bool Queue::compact(void) { // using scope resolution operator
if (front == 0) {
cout<<"Error: Queue overflow"<<endl;
return false;
}
else {
for (int i=0;i<rear-front;i++)
buffer[i]=buffer[i+front];
rear = rear - front;
}
}
```
