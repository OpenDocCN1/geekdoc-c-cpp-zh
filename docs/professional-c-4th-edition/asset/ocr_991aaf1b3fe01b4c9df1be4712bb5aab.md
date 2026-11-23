```
cout << endl;
for (auto it = cbegin(myString); it != cend(myString); ++it) {
    cout << *it;
}
cout << endl;
```

In addition to the Standard Library sequential container methods, strings provide a host of useful methods and friend functions. The string interface is actually quite a good example of a cluttered interface, one of the design pitfalls discussed in Chapter 6. The string class is discussed in detail in Chapter 2.

# Streams

Input and output streams are not containers in the traditional sense because they do not store elements. However, they can be considered sequences of elements, and as such share some characteristics with Standard Library containers. C++ streams do not provide any Standard Library-related methods directly, but the Standard Library supplies special iterators called istream_iterator and ostream_iterator that allow you to "iterate" through input and output streams. Chapter 21 explains how to use them.

# bitset

A bitset is a fixed-length abstraction of a sequence of bits. A bit can represent only two values, 1 and 0, which can be referred to as on/off, true/false, and so on. A bitset also uses the terminology set and unset. You can toggle or flip a bit from one value to the other.

A bitset is not a True Standard Library container: it's of fixed size, it's not templatized on an element type, and it doesn't support iteration. However, it's a useful utility class, which is often lumped with the containers, so a brief introduction is provided here. Consult a Standard Library Reference for a thorough summary of the bitset operations.

# bitset Basics

A bitset, defined in <bitset>, is templatized on the number of bits it stores. The default constructor initializes all fields of a bitset to 0. An alternative constructor creates a bitset from a string of 0 and 1 characters.

You can adjust the values of individual bits with the set(), reset(), and flip() methods, and you can access and set individual fields with an overloaded operator[]. Note that operator[] on a non-const object returns a proxy object to which you can assign a Boolean value, call flip(), or complement with operator~. You can also access individual fields with the test() method. Additionally, you can stream bitsets with the normal insertion and extraction operators. A bitset is streamed as a string of 0 and 1 characters.

Here is a small example:

```
bitset<10> myBitset;
myBitset.set(3);
myBitset.set(6);
```