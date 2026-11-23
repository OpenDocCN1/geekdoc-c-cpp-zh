
value of that word and a mask containing the desired bit. You can clear a bit by applying the logical AND operation to the old value of the word and the complement of the mask. These operations are illustrated by the following definitions of the functions setBit and clearBit:

```
void setBit(CharacteristicVector & cv, int k) {
    if (k < 0 || k >= RANGE_SIZE) {
        error("setBit: Bit index is out of range");
    }
    cv.words[k / BITS_PER_LONG] |= createMask(k);
}

void clearBit(CharacteristicVector & cv, int k) {
    if (k < 0 || k >= RANGE_SIZE) {
        error("setBit: Bit index is out of range");
    }
    cv.words[k / BITS_PER_LONG] &= ~createMask(k);
}
```

## Implementing the high-level set operations

Packing characteristic vectors into the bits in a word saves a large amount of space. As it happens, this same strategy also improves the efficiency of the high-level set operations of union, intersection, and set difference. The trick is to compute each word in the new characteristic vector using a single application of the appropriate bitwise operator.

As an example, the union of two sets consists of all elements that belong to either of its arguments. If you translate this idea into the realm of characteristic vectors, it is easy to see that any word in the characteristic vector of the set \( A \cup B \) can be computed by applying the logical OR operation to the corresponding words in the characteristic vectors for those sets. The result of the logical OR operation has a 1 bit in those positions in which either of its operands has a 1 bit, which is exactly what you want to compute the union.

## Summary

In this chapter, you have learned about sets, which are important to computer science as both a theoretical and a practical abstraction. The fact that sets have a well-developed mathematical foundation—far from making them too abstract to be useful—increases their utility as a programming tool. Because of that theoretical foundation, you can count on sets to exhibit certain properties and obey specific rules. By coding your algorithms in terms of sets, you can build on that same theoretical base to write programs that are easier to understand.

### Important points in this chapter include:

- A set is an unordered collection of distinct elements. The set operations used in this book appear in Table 18-3, along with their mathematical symbols.
- The interactions among the various set operators are often easier to understand if you keep in mind certain identities that indicate that two set expressions are invariably equal. Using these identities can also improve your programming practice, because they provide you with tools to simplify set operations appearing in your code.
- The set class is straightforward to implement because much of it can be layered on top of the `Map` class, using either the tree-based or hash-based representation.
- Sets of integers can be implemented very efficiently using arrays of Boolean data called `characteristic vectors`. If you use the bitwise operators provided by C++, you can pack characteristic vectors into a small number of machine words and perform such set operations as union and intersection on many elements of the vector at a time.

## Review questions

- 1. True or false: The elements of a set are unordered, so the set {3, 2, 1} and the set {1, 2, 3} represent the same set.
- 2. True or false: A set can contain multiple copies of the same element.
- 3. What sets are denoted by each of the following symbols: ∅, Z, N, and R?

| Empty set | ∅ | The set containing no elements |
|---|---|---|
| Membership | x ∈ S | True if x is an element of S |
| Nonmembership | x ∉ S | True if x is not an element of S |
| Equality | A = B | True if A and B contain exactly the same elements |
| Subset | A ⊆ B | True if all elements in A are also in B |
| Proper subset | A ⊂ B | True if A is a subset of B but the sets are not equal |
| Union | A ∪ B | The set of elements in either A, B, or both |
| Intersection | A ∩ B | The set of elements in both A and B |
| Set difference | A – B | The set of elements in A that are not also in B |

- 4. What do the symbols $\in$ and $\notin$ mean?

- 5. Use an enumeration to specify the elements of the following set:
  $\{x \mid x \in \mathbf{N} \text{ and } x \le 100 \text{ and } \sqrt{x} \in \mathbf{N}\}$

- 6. Write a rule-based definition for the following set:
  $\{0, 9, 18, 27, 36, 45, 54, 63, 72, 81\}$

- 7. What are the mathematical symbols for the operations union, intersection, and set difference?

- 8. Evaluate the following set expressions:

  - a. $\{a, b, c\} \cup \{a, c, e\}$
  - b. $\{a, b, c\} \cap \{a, c, e\}$
  - c. $\{a, b, c\} - \{a, c, e\}$
  - d. $(\{a, b, c\} - \{a, c, e\}) \cup (\{a, b, c\} - \{a, c, e\})$

- 9. What is the difference between a subset and a proper subset?

- 10. Give an example of an infinite set that is a proper subset of some other infinite set.

- 11. For each of the following set operations, draw Venn diagrams whose shaded regions illustrate the contents of the specified set expression:

  - a. $A \cup (B \cap C)$
  - b. $(A - C) \cap (B - C)$
  - c. $(A - B) \cup (B - A)$
  - d. $(A \cup B) - (A \cap B)$

- 12. Write set expressions that describe the shaded region in each of the following Venn diagrams:

![](img/0b1a45d6f24e03accf8c3b950de16661_797_0.png)

![](img/0b1a45d6f24e03accf8c3b950de16661_797_1.png)

- 13. Draw Venn diagrams illustrating each of the identities in Table 18-1.

- 14. What is the *cardinality* of a set?

- 15. The general implementation of the **Set** class uses a data structure from an earlier chapter to represent the elements of a set. What is that structure? What properties make that structure useful for this purpose?

- 16. What is a characteristic vector?

- 17. What restrictions must be placed on a set in order to use characteristic vectors as an implementation strategy?

- 18. Assuming that `RANGE_SIZE` has the value 10, diagram the characteristic vectors for the following sets:

  - a. {1, 2, 3, 4, 5, 6, 7, 8, 9}
  - b. {5}

- 19. What set is represented by the following characteristic vector:

![](img/0b1a45d6f24e03accf8c3b950de16661_798_0.png)

By consulting the ASCII chart in Table 1-2, identify the function in `<cctype>` to which this set corresponds.

- 20. In the diagrams used to represent characteristic vectors (such as the one in the preceding exercise), the type `unsigned long` is shown as taking 32 bits. Suppose that you are using a machine in which this type is represented using 64 bits instead. Does the code given in the chapter continue to work? Why or why not?

- 21. Suppose that the variables `x` and `y` are of type `unsigned short` and contain the following bit patterns:

```
x [ 0 1 0 0 1 0 1 0 0 0 0 0 1 0 0 1 0 0 1 0 0 1 ]
y [ 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 ]
```

Expressing your answer as a sequence of bits, compute the value of each of the following expressions:

  - a. `x & y`
  - b. `x | y`
  - c. `x ^ y`
  - d. `x ^ x`
  - e. `~x`
  - f. `x & ~y`
  - g. `~x & ~y`
  - h. `y >> 4`
  - i. `x << 3`
  - j. `(x >> 8) & y`

- 22. Express the values of `x` and `y` from the preceding exercise as constants using both octal and hexadecimal notation.

- 23. Suppose that the variables `x` and `mask` are both declared to be of type `unsigned`, and that the value of `mask` contains a single 1 bit in some position. What expressions would you use to accomplish each of the following operations:

  - a. Test the bit in `x` corresponding to the bit in `mask` to see if it is nonzero.
  - b. Set the bit in `x` corresponding to the bit in `mask`.
  - c. Clear the bit in `x` corresponding to the bit in `mask`.
  - d. Complement the bit in `x` corresponding to the bit in `mask`.

- 24. Write an expression that constructs a mask of type `unsigned` in which there is a single 1 bit in bit position `k`, where bits are numbered from 0 starting at the right end of the word. For example, if `k` is 2, the expression should generate the following mask:

![](img/0b1a45d6f24e03accf8c3b950de16661_799_0.png)

## Exercises

- 1. To make it easier to write programs that use the `Set` class, it would be useful for the `set.h` interface to export an overloaded version of the `>>` operator to read sets from an input stream. Insofar as possible, the `>>` operator should maintain symmetry with the `<<` operator described in the chapter. In particular, the `>>` operator should require the elements of the set to be enclosed in curly braces and separated by commas.

- 2. Write a simple test program that uses the `>>` operator from the preceding exercise to read in two sets of strings and then display the result of calling the union, intersection, and set difference operators on those sets. A sample run of this program might look like this:
