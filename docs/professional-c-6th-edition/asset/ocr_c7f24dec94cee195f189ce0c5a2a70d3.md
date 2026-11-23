You can use string as a Standard Library container just as you would use vector. Here is an example:

```
string myString;
myString.insert( cend(myString), 'h' );
myString.insert( cend(myString), 'e' );
myString.push_back( 'l' );
myString.push_back( 'l' );
myString.push_back( 'o' );
for ( const auto& letter : myString ) {
    printf( "%c*", letter );
}
printf( "\n" );
for ( auto it { cbegin(myString) }; it != cend(myString); ++it ) {
    printf( "%c", *it );
}
printf( "\n" );
```

In addition to the Standard Library sequential container member functions, strings provide a host of useful member functions and friend functions. The string interface is actually quite a good example of a cluttered interface, one of the design pitfalls discussed in Chapter 6, “Designing for Reuse.” The string class is discussed in detail in Chapter 2.

# Streams

Input and output streams are not containers in the traditional sense because they do not store elements. However, they can be considered sequences of elements and as such share some characteristics with Standard Library containers. C++ streams do not provide any Standard Library-related member functions directly, but the Standard Library supplies special iterators called istream_iterator and ostream_iterator that allow you to “iterate” through input and output streams respectively. Chapter 17 explains how to use them.

# bitset

A bitset is a fixed-length abstraction of a sequence of bits. A bit can represent only two values, 1 and 0, which can be referred to as on/off, true/false, and so on. A bitset also uses the terminology set and unset. You can toggle or flip a bit from one value to the other.

A bitset is not a true Standard Library container: it’s of fixed size, it’s not parametrized on an element type, and it doesn’t support iteration. However, it’s a useful utility class, which is often lumped with the containers, so a brief introduction is provided here. Consult a Standard Library Reference for a thorough summary of the bitset operations.

> NOTE Starting with C++23, bitset is a constexpr class, and so can be used at compile time.