
```cpp
24: int& operator[](int offSet);
25: const int& operator[](int offSet) const;
26:
27: // accessors
28: int getSize() const { return size; }
29:
30: // friend function
31: friend std::ostream& operator<<(std::ostream&, const Array&);
32:
33: private:
34: int *pType;
35: int size;
36: };
37:
38: Array::Array(int newSize):
39: size(newSize)
40: {
41: pType = new int[size];
42: for (int i = 0; i < size; i++)
43: pType[i] = 0;
44: }
45:
46: Array& Array::operator=(const Array &rhs)
47: {
48: if (this == &rhs)
49: return *this;
50:
51: delete [] pType;
52: size = rhs.getSize();
53: pType = new int[size];
54: for (int i = 0; i < size; i++)
55: pType[i] = rhs[i];
56: return *this;
57: }
58:
59: Array::Array(const Array &rhs)
60: {
61: size = rhs.getSize();
62: pType = new int[size];
63: for (int i = 0; i < size; i++)
64: pType[i] = rhs[i];
65: }
66:
67: int& Array::operator[](int offSet)
68: {
69: int size = getSize();
70: if (offSet >= 0 && offSet < size)
71: return pType[offSet];
72: throw XBoundary();
73: return pType[offSet];
74: }
75:
76: const int& Array::operator[](int offSet) const
77: {
78: int size = getSize();
79: if (offSet >= 0 && offSet < size)
80: return pType[offSet];
81: return pType[offSet];
```
```

## LISTING 24.1 Continued

```
82: }
83:
84: std::ostream& operator<<(std::ostream& output,
85: const Array& array)
86: {
87: for (int i = 0; i < array.getSize(); i++)
88: output << "[" << i << "] " << array[i] << " \n";
89: }
90: }
91:
92: int main()
93: {
94: Array intArray(20);
95: try
96: {
97: for (int j = 0; j < 100; j++)
98: {
99: intArray[j] = j;
100: std::cout << "intArray[" << j
101: << "] OK ..." << "\n";
102: }
103: }
104: catch (XBoundary)
105: {
106: std::cout << "Unable to process your input\n";
107: }
108: std::cout << "Done\n";
109: return 0;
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

Listing 24.1 presents a somewhat stripped-down Array class, created just to illustrate this simple use of exceptions. On lines 6–12, a simple exception class is declared, XBoundary.

The most important thing to notice about this class is that there is absolutely nothing that makes it an exception class. Any class will do just fine to handle exceptions.

What makes this an exception is only that it is thrown, as shown on line 71, and that it is caught, as shown on line 104.

The offset operators throw XBoundary when the client of the class attempts to access data outside the array (lines 71 and 80). This is superior to the way normal arrays handle such a request; they just return whatever garbage happens to be in memory at that location, a surefire way to crash the program.

On line 95, a try block begins that ends on line 103. Within that try block, 100 integers are added to the array that was declared on line 94.

On line 104, the catch block to catch XBoundary exceptions is declared.

## Using try and catch Blocks

Figuring out where to put try blocks is the hardest part of using exceptions; it is not always obvious which actions might raise an exception. The next question is where to catch the exception. It might be that you’ll want to throw all memory exceptions where the memory is allocated, but you’ll want to catch the exceptions high in the program where you deal with the user interface.

When trying to determine try block locations, look to where you allocate memory or use resources. Other things to look for are out-of-bounds errors and illegal input.

## Catching Exceptions

Catching exceptions works as follows: When an exception is thrown, the call stack is examined. The call stack is the list of function calls created when one part of the program invokes another function.

The call stack tracks the execution path. If main() calls the function Animal::getFavoriteFood(), and getFavoriteFood() calls Animal::lookupPreferences(), which in turn calls fstream::operator>>( ), all these are on the call stack. A recursive function might be on the call stack many times.

The exception is passed up the call stack to each enclosing block. As the stack is unwound, the destructors for local objects on the stack are invoked and the objects are destroyed.

After each try block are one or more catch statements. If the exception matches one of the catch statements, it is considered to be handled by having that statement execute. If it doesn't match any, the unwinding of the stack continues.

If the exception reaches all the way to the beginning of the program (main()) and is still not caught, the function terminate() is called, which in turn calls abort() to abort the program.

It is important to note that the exception unwinding of the stack is a one-way street. As it progresses, the stack is unwound, and objects on the stack are destroyed. There is no going back: After the exception is handled, the program continues after the try block of the catch statement that handled the exception.

In the Exception program, execution continues on line 104, the first line after the try block of the catch statement that handled the XBoundary exception. When an exception is raised, program flow continues after the catch block, not after the point where the exception was thrown.

## More Than One Catch

It is possible for more than one condition to cause an exception. In this case, the catch statements can be lined up one after another, much like the conditions in a switch statement. The equivalent to the default statement is the “catch everything” statement, indicated by catch(...).

Be careful about putting in two catch statements where one catch is a base class and the other catch is a derived class that is more specific. The code will actually do the steps of both catch statements, sometimes you want that behavior and sometimes you don’t, but you should be aware of this.

## Catching by Reference and Polymorphism

You can take advantage of the fact that exceptions are just classes to use them polymorphically. By passing the exception by reference, you can use the inheritance hierarchy to take the appropriate action based on the runtime type of the exception.

The PolyException program Listing 24.2 illustrates using exceptions polymorphically.

## LISTING 24.2 The Full Text of PolyException.cpp

```
1: #include <iostream>
2:
3: const int defaultSize = 10;
4:
5: // define the exception classes
6: class XBoundary {};
7:
8: class XSize
9: {
10: public:
11: XSize(int newSize):size(newSize) {}
12: ~XSize(){}
13: virtual int getSize() { return size; }
14: virtual void printError()
15: {
16: std::cout << " Size error. Received: "
17: << size << " \n";
18: }
19: protected:
20: int size;
21: };
22:
23: class XTooBig : public XSize
24: {
25: public:
26: XTooBig(int size):XSize(size) {}
27: virtual void printError()
28: {
29: std::cout << " Too big! Received: ";
30: std::cout << XSize::size << " \n";
31: }
32: };
33:
34: class XTooSmall : public XSize
35: {
36: public:
37: XTooSmall(int size):XSize(size) {}
38: virtual void printError()
39: {
40: std::cout << " Too small! Received: ";
41: std::cout << XSize::size << " \n";
42: }
43: };
44:
45: class XZero : public XTooSmall
46: {
47: public:
48: XZero(int newSize):XTooSmall(newSize){}
```

## LISTING 24.2 Continued

```
47: virtual void printError()
48: {
49: std::cout << "Zero Received: ";
50: std::cout << XSize::size << " \n";
51: }
52: };
53:
54: class XNegative : public XSize
55: {
56: public:
57: XNegative(int size):XSize(size) {}
58: virtual void printError()
59: {
60: std::cout << "Negative! Received: ";
61: std::cout << XSize::size << " \n";
62: }
63: };
64:
65: class Array
66: {
67: public:
68: // constructors
69: Array(int size = defaultSize);
70: Array(const Array &rhs);
71: ~Array() { delete [] pType; }
72:
73: // operators
74: Array& operator=(const Array&);
75: int& operator[](int offSet);
76: const int& operator[](int offSet) const;
77:
78: // accessors
79: int getSize() const { return size; }
80:
81: // friend function
82: friend std::ostream& operator<< (std::ostream&, const Array&);
83:
84:
85: private:
86: int *pType;
87: int size;
88: };
89:
90: Array::Array(int newSize):
91: size(newSize)
92: {
93: if (newSize == 0)
94: throw XZero(size);
95:
96: if (newSize < 0)
97: throw XNegative(size);
98:
99: if (newSize < 10)
100: throw XTooSmall(size);
101:
102: if (newSize > 30000)
103: throw XTooBig(size);
```
