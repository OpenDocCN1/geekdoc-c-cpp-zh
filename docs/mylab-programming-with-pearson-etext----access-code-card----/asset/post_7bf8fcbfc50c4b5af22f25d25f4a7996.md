
**15.16** What happens when you erase a container element that contains a pointer to a dynamically allocated object?
**15.17** Describe the multiset ordered associative container.
**15.18** How might a multimap ordered associative container be used in a credit card transaction processing system?
**15.19** Write a statement that creates and initializes a multimap of strings and ints with three key-value pairs.
**15.20** Explain the push, pop and top operations of a stack.
**15.21** Explain the push, pop, front and back operations of a queue.
**15.22** How does inserting an item in a priority_queue differ from inserting an item in virtually any other container?

## Programming Exercises

**15.23** **(Palindromes)** Write a function template palindrome that takes a vector parameter and returns true or false according to whether the vector does or does not read the same forward as backward (e.g., a vector containing 1, 2, 3, 2, 1 is a palindrome, but a vector containing 1, 2, 3, 4 is not).

**15.24** **(Sieve of Eratosthenes with bitset)** This exercise revisits the Sieve of Eratosthenes for finding prime numbers that we discussed in Exercise 7.27. Use a bitset to implement the algorithm. Your program should display all the prime numbers from 2 to 1023, then allow the user to enter a number to determine whether that number is prime.

**15.25** **(Sieve of Eratosthenes)** Modify Exercise 15.24, the Sieve of Eratosthenes, so that, if the number the user inputs into the program is not prime, the program displays the prime factors of the number. Remember that a prime number’s factors are only 1 and the prime number itself. Every nonprime number has a unique prime factorization. For example, the factors of 54 are 2, 3, 3 and 3. When these values are multiplied together, the result is 54. For the number 54, the prime factors output should be 2 and 3.

**15.26** **(Prime Factors)** Modify Exercise 15.25 so that, if the number the user inputs into the program is not prime, the program displays the prime factors of the number and the number of times each prime factor appears in the unique prime factorization. For example, the output for the number 54 should be
The unique prime factorization of 54 is: 2 * 3 * 3 * 3

## Recommended Reading

Abrahams, D., and A. Gurtovoy. C++ Template Metaprogramming: Concepts, Tools, and Techniques from Boost and Beyond. Boston: Addison-Wesley Professional, 2004.
Ammeraal, L. STL for C++ Programmers. New York: John Wiley & Sons, 1997.
Austern, M. H. Generic C++ Programming and the STL: Using and Extending the C++ Standard Template Library. Boston: Addison-Wesley, 2000.
Becker, P. The C++ Standard Library Extensions: A Tutorial and Reference. Boston: Addison-Wesley Professional, 2006.
Glass, G., and B. Schuchert. The STL <Primer>. Upper Saddle River, NJ: Prentice Hall PTR, 1995.
Heller, S., and Chrysalis Software Corp., C++: A Dialog: Programming with the C++ Standard Library. New York, Prentice Hall PTR, 2002.
Josuttis, N. The C++ Standard Library: A Tutorial and Reference (2nd edition). Boston: Addison-Wesley Professional, 2012.
Josuttis, N. The C++ Standard Library: A Tutorial and Handbook. Boston: Addison-Wesley, 2000.
Karlsson, B. Beyond the C++ Standard Library: An Introduction to Boost. Boston: Addison-Wesley Professional, 2005.
Koenig, A., and B. Moo. Ruminations on C++. Boston: Addison-Wesley, 1997.
Lippman, S., J. Lajoie, and B. Moo. C++ Primer (Fifth Edition). Boston: Addison-Wesley Professional, 2012.
Meyers, S. Effective STL: 50 Specific Ways to Improve Your Use of the Standard Template Library. Boston: Addison-Wesley, 2001.
Musser, D. R., G. Derge and A. Saini. STL Tutorial and Reference Guide: C++ Programming with the Standard Template Library, Second Edition. Boston: Addison-Wesley, 2010.
Musser, D. R., and A. A. Stepanov. “Algorithm-Oriented Generic Libraries,” Software Practice and Experience, Vol. 24, No. 7, July 1994.
Nelson, M. C++ Programmer’s Guide to the Standard Template Library. Foster City, CA: Programmer’s Press, 1995.
Pohl, I. C++ Distilled: A Concise ANSI/ISO Reference and Style Guide. Boston: Addison-Wesley, 1997.
Reese, G. C++ Standard Library Practical Tips. Hingham, MA: Charles River Media, 2005.
Robson, R. Using the STL: The C++ Standard Template Library, Second Edition. New York: Springer, 2000.
Schildt, H. STL Programming from the Ground Up, Third Edition. New York: McGraw-Hill Osborne Media, 2003.
Schildt, H. STL Programming from the Ground Up. New York: Osborne McGraw-Hill, 1999.
Stepanov, A., and M. Lee. “The Standard Template Library,” Internet Distribution 31 October 1995 <www.cs.rpi.edu/~musser/doc.ps>.
Stroustrup, B. “C++11—the New ISO C++ Standard” <www.stroustrup.com/C++11FAQ.html>.
Stroustrup, B. “Making a vector Fit for a Standard,” The C++ Report, October 1994.
Stroustrup, B. The Design and Evolution of C++. Boston: Addison-Wesley, 1994.
Stroustrup, B. The C++ Programming Language, Fourth Edition. Boston: Addison-Wesley Professional, 2013.
Stroustrup, B. The C++ Programming Language, Third Edition. Boston: Addison-Wesley, 2000.
Vandevoorde, D., and N. Josuttis. C++ Templates: The Complete Guide. Boston: Addison-Wesley, 2003.
Vliet, M. J., “An Introduction to the Standard Template Library,” The C++ Report, Vol. 6, No. 8, October 1994.
Wilson, M. Extended STL, Volume I: Collections and Iterators. Boston: Addison-Wesley, 2007.

> The historian is a prophet in reverse.
> —Friedrich von Schlegel

> Attempt the end, and never stand to doubt. Nothing's so hard but search will find it out.
> —Robert Herrick

## Objectives

In this chapter you'll:

- Program with many of the dozens of Standard Library algorithms.
- Use iterators with algorithms to access and manipulate the elements of Standard Library containers.
- Pass function pointers, function objects and lambda expressions into Standard Library algorithms.

![](img/0310f3cd20c160f0738f75124d000f05_725_0.png)

| 16.1 Introduction | 16.3.7 swap, iter_swap and swap_ranges |
| 16.2 Minimum Iterator Requirements | 16.3.8 copy_backward, merge, unique and reverse |
| 16.3 Algorithms | 16.3.9 inplace_merge, unique_copy and reverse_copy |
| 16.3.1 fill, fill_n, generate and generate_n | 16.3.10 Set Operations |
| 16.3.2 equal, mismatch and lexicographical_compare | 16.3.11 Set Operations: upper_bound and equal_range |
| 16.3.3 remove, remove_if, remove_copy and remove_copy_if | 16.3.12 Heapsort |
| 16.3.4 replace, replace_if, replace_copy and replace_copy_if | 16.3.13 min, max, minmax and minmax_element |
| 16.3.5 Mathematical Algorithms | 16.4 Function Objects |
| 16.3.6 Basic Searching and Sorting Algorithms | 16.5 Lambda Expressions |
| 16.6 Standard Library Algorithm Summary | |
| 16.7 Wrap-Up | |

Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

## 16.1 Introduction

This chapter continues our discussion of the Standard Library's containers, iterators and algorithms by focusing on algorithms that perform common data manipulations such as searching, sorting and comparing elements or entire containers. The Standard Library provides over 90 algorithms, many of which are new in C++11. The complete list can be found in Sections 25 and 26.7 of the C++ standard document and there are various online references where you can learn about each algorithm, such as en.cppreference.com/w/cpp/algorithm. Most of them use iterators to access container elements. As you'll see, various algorithms receive a function pointer (a pointer to a function's code) as an argument. Such algorithms use the pointer to call the function—typically with one or two container elements as arguments. We'll introduce function pointers in more detail in this chapter. Later in the chapter we'll present the concept of a function object, which is similar to a function pointer but is implemented as an object of a class that has an overloaded function-call operator (operator()) so that the object can be used like a function name. Finally, we'll introduce lambda expressions—C++11's new shorthand mechanism for creating anonymous function objects (that is, function objects that do not have names).

## 16.2 Minimum Iterator Requirements

With few exceptions, the Standard Library separates algorithms from containers. This makes it much easier to add new algorithms. An important part of every container is the type of iterator it supports (Fig. 15.7). This determines which algorithms can be applied to the container. For example, both vectors and arrays support random-access iterators that provide all of the iterator operations shown in Fig. 15.9. All Standard Library algorithms can operate on vectors and the ones that do not modify a container's size can also operate on arrays. Each Standard Library algorithm that takes iterator arguments requires those iterators to provide a minimum level of functionality. If an algorithm requires a forward iterator, for example, that algorithm can operate on any container that supports forward iterators, bidirectional iterators or random-access iterators.
