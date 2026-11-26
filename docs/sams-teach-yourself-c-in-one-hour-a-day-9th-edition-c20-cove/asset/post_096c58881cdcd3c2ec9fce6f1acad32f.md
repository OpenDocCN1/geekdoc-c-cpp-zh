
| DO | DON'T |
|---|---|
| DO use smart pointer classes to manage memory and resources. | DON'T use deprecated smart pointers such as the `std::auto_ptr`. Use `std::unique_ptr` instead. |

## Summary

In this lesson, you learned the basics of smart pointers. You saw how using the right smart pointers can help reduce allocation and object ownership-related problems. You also explored the different smart pointer types and learned that it is important to know the behavior of a smart pointer class before adopting it in an application. You now know that you should not use `std::auto_ptr` as it invalidates the source during a copy or an assignment. You also learned about smart pointer classes such as `std::unique_ptr`.

## Q&A

Q. I need a vector of pointers. Should I choose `auto_ptr` as the object type to be held in the vector?

A. As a rule, you should never use `std::auto_ptr`. It has been deprecated. A single copy or assignment operation can render the source object unusable.

Q. What two operators does a class always need to overload in order to be called a smart pointer class?

A. A class always need to overload the operators `*` and `->`. They help use objects of the class with regular pointer semantics.

Q. I have an application in which `Class1` and `Class2` each hold member attributes that point to objects of the other's type. Should I use a reference-counted pointer in this scenario?

A. You probably shouldn't do this because of the cyclic dependency that will keep the reference count from going down to zero and that will consequently keep objects of the two classes permanently in the heap.

Q. A string class dynamically manages character arrays on the free store. Is a string class therefore a smart pointer, too?

A. No, it isn't. A string class typically doesn't implement the operators `*` and `->` and therefore cannot be classified as a smart pointer.

## Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered and exercises to provide you with experience using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before continuing to the next lesson.

## Quiz

- 1. Where would you look before writing your own smart pointer for an application?
- 2. Would a smart pointer slow down an application significantly?
- 3. Where can reference-counted smart pointers hold the reference count data?
- 4. Should the linked list mechanism used by reference-linked pointers be singly or doubly linked?

## Exercises

- 1. BUG BUSTERS: What is the error in the following code?

```
std::auto_ptr<SampleClass> object(new SampleClass());
std::auto_ptr<SampleClass> anotherObject(object);
object->DoSomething();
anotherObject->DoSomething();
```

- 2. Use the unique_ptr class to instantiate a Carp that inherits from Fish. Pass the object as a Fish pointer and comment on slicing, if any.

- 3. BUG BUSTERS: What is the error in the following code?

```
std::unique_ptr<Tuna> myTuna(new Tuna);
std::unique_ptr<Tuna> copyTuna;
copyTuna = myTuna;
```

## Lesson 27. Using Streams for Input and Output

You have actually been using streams all through this book, starting with Lesson 1, "Getting Started," in which you displayed "Hello World!" on the screen by using `std::cout`. It's time to give this part of C++ its due attention and examine streams from a practical point of view.

In this lesson, you find out

- What streams are and how they are used
- How to write to and read from files by using streams
- Useful C++ stream operations

### The Concept of Streams

Say that you are developing a program that reads from the disk, writes data to the display, reads user input from the keyboard, and saves data on the disk. Wouldn't it be useful if you could treat all read activities and write activities using similar patterns, regardless of what device or location the data is coming from or going to? This is exactly what C++ streams offer you!

Streams offer a consistent way of programming read and write logic (in other words, input and output). You use the same stream syntax in reading data from the disk as you would in accepting user input from the keyboard. Similarly, you use the same stream syntax in writing data to the display as you would in writing data to the disk. You need to use the right stream class, and the implementation within the class takes care of device- and OS-specific details.

To see how streams work, we can refer to a relevant line from your first C++ program, Listing 1.1 in Lesson 1:

```
std::cout << "Hello World!" << std::endl;
```

That's right: `std::cout` is a stream object of the class `ostream` for console output. To use `std::cout` in Listing 1.1, you included the header `<iostream>`, which supplies this and other functionality, such as `std::cin`, which allows you to read from a stream.

So, what do I mean when I say that streams allow consistent and device-specific access? If you were to write "Hello World!" to a text file, you would use this syntax on the file stream object `fsHello`:

```
fsHello << "Hello World!" << endl; // "Hello World!" into a file stream
```

As you can see, after you've chosen the right stream class in C++, writing "Hello World!" to a file isn't too different from writing it to the display.

### Tip

The operator <<, which you use when writing into a stream, is called the stream insertion operator. You use it when writing to the display, to a file, and so on.

The operator >>, which you use when reading a stream into a variable, is called the stream extraction operator. You use it when reading input from the keyboard, from a file, and so on.

In this lesson, you study streams from a practical point of view.

### Important C++ Stream Classes and Objects

C++ provides a set of standard classes and headers that help you perform some important and commonly used I/O operations. Table 27.1 lists commonly used C++ stream classes.

Table 27.1 Commonly Used C++ Stream Classes in the std Namespace

| Class/Object | Description |
| --- | --- |
| cout | Standard output stream, typically redirected to the console |
| cin | Standard input stream, typically used to read data into variables |
| cerr | Standard output stream for errors |
| fstream | Input and output stream class for file operations; inherits from ofstream and ifstream |
| ofstream | Output stream class for file operations—that is, used to create files |
| ifstream | Input stream class for file operations—that is, used to read files |
| stringstream | Input and output stream class for string operations; inherits from istringstream and ostringstream; typically used to perform conversions from (or to) string and other types |

### Note

cout, cin, and cerr are global objects of the stream classes ostream, istream, and ostream, respectively. As global objects, they're initialized before main() starts.

When using a stream class, you have the option of specifying manipulators that perform specific actions for you. `std::endl` is one such manipulator that you have been using throughout this book to insert a newline character:

```
std::cout << "This line ends here" << std::endl;
```

Table 27.2 describes a few other manipulators.

Table 27.2 Frequently Used Manipulators in the std Namespace for Working with Streams

| Manipulator | Description |
| --- | --- |
| Output Manipulators | |
| endl | Inserts a newline character and flushes the stream buffer |
| ends | Inserts a null character |
| Radix Manipulators | |
| dec | Instructs a stream to interpret input or display output in decimal |
| hex | Instructs a stream to interpret input or display output in hexadecimal |
| oct | Instructs a stream to interpret input or display output in octal |
| Representation Manipulators | |
| fixed | Instructs a stream to display in fixed-point notation |
| scientific | Instructs a stream to display in scientific notation |
| Manipulators Supplied by Header <iomanip> | |
| setprecision | Sets decimal point precision as a parameter |
| setw | Sets field width as a parameter |
| setfill | Sets fill character as a parameter |
| setbase | Sets the radix/base, akin to using dec, hex, or oct as a parameter |
| setiosflag | Sets flags via a mask input parameter of type std::ios_base::fmtflags |
| resetiosflag | Restores defaults for a particular type specified by the type contained in std::ios_base::fmtflags |
