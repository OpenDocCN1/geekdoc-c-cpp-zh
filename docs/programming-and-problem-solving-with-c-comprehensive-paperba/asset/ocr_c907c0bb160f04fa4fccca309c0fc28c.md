# A Word of Caution

If you develop your programs using an integrated development environment (IDE) in which the editor, compiler, and linker are bundled into one application, you must be careful when using templates. With an IDE, you are typically asked to define a “project”—a list of the individual files that constitute a program. With Chapter 13’s List class comprising two files (list.h and list.cpp) and your client code located in a file myprog.cpp, you would compile separately myprog.cpp and list.cpp in your project. The key idea is that these two files are compiled separately and then their object code files are linked (by the linker) to form an executable file.

With templates, this situation may change. We do not want to separately compile myprog.cpp and glist.h (or glist.cpp if we’re using the second approach to organizing the code). The solution in this case is to specify only myprog.cpp in the project. Because myprog.cpp says to include glist.h, and glist.h either contains the implementation code or says to include glist.cpp, the compiler receives all of the source code to compile at once.

# QUICK CHECK

# 16.1.1 What kind of ADT does a template enable us to write? (pp. 830–831)

16.1.2 In mathematics, an ordered pair is a pair of numbers written in the form (a, b). Rewrite the following OrdPair declaration as a class template so that clients can manipulate ordered pairs of any simple type, not just ordered pairs of ints. (pp. 831–832)

```
class OrdPair
{
public:
    int First() const; // Returns first component of the pair
    int Second() const; // Returns second component of the pair
    void Print() const; // Outputs the pair
    OrdPair(int m, int n); // Constructor; creates ordered pair (m,n)
private:
    int first;
    int second;
};
```

16.1.3 Given the OrdPair class template from Question 16.1.2, write client code that declares three class objects named pair1, pair2, and pair3 that represent the ordered pairs (5, 6), (2.95, 6.34), and ('*', '#'), respectively, and prints the ordered pairs represented by pair1, pair2, and pair3. (pp. 832–834)

16.1.4 Given the OrdPair class template from Question 16.1.2, write function definitions for the member functions. (pp. 832–834)

16.1.5 What is a generic data type? (p. 831)

16.1.6 What is a class template? (p. 831)

16.1.7 What are the two limitations of the List ADT defined in Chapter 13 as discussed in this section? (pp. 830–831)

16.1.8 What is the concrete class known as once it is generated from a template class? (p. 833)

16.1.9 What mechanism is used in C++ to pass a reference parameter to a function that is as safe as passing a parameter by value? (p. 834)