# Defining a hash function for strings

Although Figure 15-8 defines the implementations of the methods in the `HashMap` class, it does not include the `hashCode` function that sits at the heart of the hashing algorithm. The `hashCode` function—or, more correctly, the collection of overloaded `hashCode` functions for each possible key type—is not defined as a method in the `HashMap` class but instead appears as a free function. For that reason, the prototypes and implementations for those functions will be split between the `hashmap.h` and `hashmap.cpp` files, just as they have been in the libraries you have been writing since Chapter 2.

Although they are typically short, hash functions tend to be subtle and difficult to understand on a first reading. The hash function for strings used in the `HashMap` class, which was developed by Daniel J. Bernstein, Professor of Mathematics at the University of Illinois at Chicago, looks like this:

```
const int HASH_SEED = 5381;
const int HASH_MULTIPLIER = 33;
const int HASH_MASK = unsigned(-1) >> 1;

int hashCode(string str) {
    unsigned hash = HASH_SEED;
    int n = str.length();
    for (int i = 0; i < n; i++) {
        hash = HASH_MULTIPLIER * hash + str[i];
    }
    return int(hash & HASH_MASK);
}
```

The hash function used for strings in any particular library will presumably not look exactly like this one, but most implementations will have much the same structure. In this implementation, the code iterates through each character in the key, updating a value stored in the local variable `hash`, which is declared as an `unsigned` integer and initialized to the seemingly random constant 5381. On each loop cycle, the `hashCode` function multiplies the previous value of `hash` by a constant called `HASH_MULTIPLIER` and then adds the ASCII value of the current character. At the end of the loop, the result is not simply the value of `hash` but instead computed by means of the rather odd-looking expression

```
int(hash & HASH_MASK)
```

Given the amount of confusing code present in such a short function, you should feel perfectly justified in deciding that the intricacies of the `hashCode` function are not worth understanding in detail. The point of all the complexity is to ensure that the results of the `hashCode` function are as unpredictable as possible given a