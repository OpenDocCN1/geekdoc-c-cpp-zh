
Research and real-world experience have consistently shown that the later in the development process you find a problem, the more it costs to fix. The least expensive problems to fix are the ones you avoid creating. The next cheapest are those that the compiler spots. The C++ language standard forces compilers to put a lot of energy into reporting a growing list of errors at compile time.

Bugs that are compiled but caught at the first test—those that crash every time—are less expensive to find and fix than those that only crash once in a while.

A bigger problem than logic or syntactic bugs is unnecessary fragility: Your program works just fine if the user enters a number when you ask for one, but it crashes if the user enters letters. Other programs crash if they run out of memory, or if the hard disk is full, or if the Internet connection drops.

To combat this fragility, programmers strive to make their programs bulletproof. A bulletproof program is one that can handle anything that comes up at runtime, from bizarre user input to running out of memory. If you watch out and prepare for these things, you can avoid a crash.

## Handling the Unexpected

Programmers use design reviews and exhaustive testing to find logic errors.

A different kind of error that may arise is called an exception.

Exceptions take their name from exceptional circumstances. Some things that may occur in a program can’t be eliminated. Instead, you only can prepare for them. For example, computers will run out of memory from time to time. That’s not something a programmer can prevent. Programs only can respond when it occurs, using one of these approaches:

- Crash the program.
- Inform the user and exit gracefully.
- Inform the user and allow the user to try to recover and continue.
- Take corrective action and continue without alerting the user.

Although it is not necessary or even desirable for every program you write to automatically and silently recover from all exceptional circumstances, it is clear that you must do better than crashing.

C++ exception handling provides a type-safe, integrated technique for coping with the predictable but unusual conditions that arise while running a program.

## Exceptions

In C++, an exception is an object that is passed from the area of code where a problem occurs to the part of the code that is going to handle the problem. When an exception occurs it is said to be thrown. When an exception is handled, it is said to be caught.

The type of the exception determines which area of code will handle the problem. The contents of the object thrown as an exception may be used to provide feedback on the problem to the user.

The basic idea behind exceptions is fairly straightforward:

- The actual allocation of resources (for example, the allocation of memory or the locking of a file) is usually done at a very low level in the program.
- The logic of what to do when an operation fails, memory cannot be allocated, or a file cannot be locked is usually high in the program, with the code for interacting with the user.
- Exceptions provide an error path from the code that allocates resources to the code that can handle the error condition. If there are intervening layers of functions, they are given an opportunity to clean up memory allocations, but are not required to include code whose only purpose is to pass along the error condition.

## How Exceptions are Used

A try block is created to surround areas of code that might have a problem and throw an exception. For example:

```
try
{
    someDangerousFunction();
}
```

A catch block is the block immediately following a try block in which exceptions are handled. For example:

```
try
{
    someDangerousFunction();
}
catch (outOfMemory)
{
    // take action to recover from low memory condition
}
catch (fileNotFound)
{
    // take action when a file is not found
}
```

The basic steps in using exceptions are these:

- 1. Identify those areas of the program in which you begin an operation that might raise an exception, and put them in try blocks.

- 2. Create catch blocks to catch the exceptions if they are thrown, to clean up allocated memory, and to inform the user as appropriate. The Exception program in Listing 24.1 illustrates the use of both try blocks and catch blocks.

## NOTE

> When an exception is thrown (or raised), control transfers to the catch block immediately following the current try block.

## LISTING 24.1 The Full Text of Exception.cpp

```
1: #include <iostream>
2:
3: const int defaultSize = 10;
4:
5: // define the exception class
6: class XBoundary
7: {
8:   public:
9:     XBoundary() { }
10:    ~XBoundary() { }
11:   private:
12: };
13:
14: class Array
15: {
16:   public:
17:     // constructors
18:     Array(int size = defaultSize);
19:     Array(const Array & rhs);
20:    ~Array() { delete [] pType; }
21:
22:     // operators
23:     Array& operator=(const Array&);
24:     int& operator[](int offset);
25:     const int& operator[](int offset) const;
26:
27:     // accessors
28:     int getSize() const { return size; }
29:
30:     // friend function
31:     friend std::ostream& operator<<(std::ostream&, const Array&);
32:
33: private:
34:     int *pType;
35:     int size;
36: };
38: Array::Array(int newSize) :
39:     size(newSize)
40: {
41:     pType = new int[size];
42:     for (int i = 0; i < size; i++)
43:         pType[i] = 0;
44: }
46: Array& Array::operator=(const Array &rhs)
47: {
48:     if (this == &rhs)
49:         return *this;
50:     delete [] pType;
51:     size = rhs.getSize();
52:     pType = new int[size];
53:     for (int i = 0; i < size; i++)
54:         pType[i] = rhs[i];
55:     return *this;
56: }
58: Array::Array(const Array &rhs)
59: {
60:     size = rhs.getSize();
61:     pType = new int[size];
62:     for (int i = 0; i < size; i++)
63:         pType[i] = rhs[i];
64: }
65: 
67: int& Array::operator[](int offset)
68: {
69:     if (offset >= size)
70:         throw XBoundary();
71:     return pType[offset];
72: }
75: const int& Array::operator[](int offSet) const
76: {
77:     int size = getSize();
78:     if (offset >= 0 && offset < size)
79:         return pType[offSet];
80:     throw XBoundary();
81:     return pType[offSet];
82: }
83:
84: std::ostream& operator<<(std::ostream& output,
85:     const Array& array)
86: {
87:     for (int i = 0; i < array.getSize(); i++)
88:         output << "[" << i << "] " << array[i] << "\n";
89:     return output;
90: }
91:
92: int main()
93: {
94:     Array intArray(20);
95:     try
96:     {
97:         for (int j = 0; j < 100; j++)
98:         {
99:             intArray[j] = j;
100:             std::cout << "intArray[" << j
101:                 << "] OK ..." << '\n';
102:         }
103:     }
104:     catch (XBoundary)
105:     {
106:         std::cout << "Unable to process your input\n";
107:     }
108:     std::cout << "Done\n";
109:     return 0;
110: }
```

Running the program produces this output:

```
intArray[0] OK ...
intArray[1] OK ...
intArray[2] OK ...
intArray[3] OK ...
intArray[4] OK ...
intArray[5] OK ...
intArray[6] OK ...
intArray[7] OK ...
intArray[8] OK ...
intArray[9] OK ...
intArray[10] OK ...
intArray[11] OK ...
intArray[12] OK ...
intArray[13] OK ...
intArray[14] OK ...
intArray[15] OK ...
intArray[16] OK ...
intArray[17] OK ...
intArray[18] OK ...
intArray[19] OK ...
Unable to process your input
Done
```

Listing 24.1 presents a somewhat stripped-down `Array` class, created just to illustrate a simple use of exceptions. On lines 6–12, an exception class is declared called `XBoundary`.

The most important thing to notice about this class is that there is absolutely nothing that makes it an exception class. Any class will do just fine to handle exceptions. What makes this an exception is that it is thrown, as shown on line 71, and that it is caught, as shown on line 104.

The offset operators throw `XBoundary` when the client of the class attempts to access data outside the array (lines 71 and 80). This is superior to the way normal arrays handle such a request; they just return whatever happens to be in memory at that location, a surefire way to crash the program.

On line 95, a `try` block begins that ends on line 103. Within that `try` block, 100 integers are added to the array that was declared on line 94.

On line 104, the `catch` block to catch `XBoundary` exceptions is declared.

## Using try and catch Blocks

Figuring out where to put `try` blocks is the hardest part of using exceptions; it is not always obvious which actions might raise an exception. The next question is where to catch the exception. You might want to throw all memory exceptions where the memory is allocated, but to catch the exceptions high in the program where you deal with the user interface.

When trying to determine `try` block locations, look for where you allocate memory or use resources. Other things to look for are out-of-bounds errors and illegal input.

## Catching Exceptions

Catching exceptions works as follows: When an exception is thrown, the call stack is examined. The call stack is the list of function calls created when one part of the program invokes another function.

The call stack tracks the execution path. If `main()` calls the function `Animal::getFavoriteFood()`, and `getFavoriteFood()` calls
