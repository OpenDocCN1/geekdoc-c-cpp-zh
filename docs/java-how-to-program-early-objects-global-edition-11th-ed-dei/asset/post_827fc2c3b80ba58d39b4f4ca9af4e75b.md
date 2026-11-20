
| Digit | Letters | Digit | Letters | Digit | Letters |
|---|---|---|---|---|---|
| 2 | A B C | 5 | J K L | 8 | T U V |
| 3 | D E F | 6 | M N O | 9 | W X Y |
| 4 | G H I | 7 | P R S | | |

Fig. 15.19 | Telephone keypad digits and letters.

know that the number corresponds to the letters “PETCARE.” An automotive dealership would be pleased to know that the dealership number, 639-2277, corresponds to “NEWCARS.”

Write a program that, given a seven-digit number, uses a formatter object to write to a file every possible seven-letter word combination corresponding to that number. There are 2,187 (3^7) such combinations. Avoid phone numbers with the digits 0 and 1.

### 15.8 (File Encryption and Decryption)
Encryption is the process of encoding messages in order to prevent unauthorized parties from reading them. The reverse operation is decryption which aims to restore the original messages. The Caesar cipher is a simple encryption algorithm that replaces each letter in a message with a letter farther along in the alphabet. The key is the number of letters you shift. For example, if the original message was “welcome” and the key is one, the encrypted message will be “xfmdnpf”. Write an application to encrypt and decrypt text files. Your application should use a GUI to interact with the user. It should use JTextFields for the input file, the output file, the key, an “Encrypt” button and a “Decrypt” button. Your program should read files from, and save files in, the same folder as the application.

## Making a Difference

### 15.9 (Phishing Scanner)
Phishing is a form of identity theft in which, in an e-mail, a sender posing as a trustworthy source attempts to acquire private information, such as your user names, passwords, credit-card numbers and social security number. Phishing e-mails claiming to be from popular banks, credit-card companies, auction sites, social networks and online payment services may look quite legitimate. These fraudulent messages often provide links to spoofed (fake) websites where you’re asked to enter sensitive information.

Search online for phishing scams. Also check out the Anti-Phishing Working Group

http://www.antiphishing.org

and the FBI’s Cyber Investigations website

http://www.fbi.gov/about-us/investigate/cyber/cyber

where you’ll find information about the latest scams and how to protect yourself.

Create a list of 30 words, phrases and company names commonly found in phishing messages. Assign a point value to each based on your estimate of its likelihood to be in a phishing message (e.g., one point if it’s somewhat likely, two points if moderately likely, or three points if highly likely). Write an application that scans a file of text for these terms and phrases. For each occurrence of a keyword or phrase within the text file, add the assigned point value to the total points for that word or phrase. For each keyword or phrase found, output one line with the word or phrase, the number of occurrences and the point total. Then show the point total for the entire message. Does your program assign a high point total to some actual phishing e-mails you’ve received? Does it assign a high point total to some legitimate e-mails you’ve received?

## Generic Collections

### Objectives

- Learn what collections are.
- Use class Arrays for array manipulations.
- Learn the type-wrapper classes that enable programs to process primitive data values as objects.
- Understand the boxing and unboxing that occurs automatically between objects of the type-wrapper classes and their corresponding primitive types.
- Use prebuilt generic data structures from the collections framework.
- Use various algorithms of the Collections class to process collections.
- Use iterators to “walk through” a collection.
- Learn about synchronization and modifiability wrappers.
- Learn about Java SE 9 new factory methods for creating small immutable Lists, Sets and Maps.

![](img/4280821619cd5e3c795c4b5e26f298e0_704_0.png)

- 16.1 Introduction
- 16.2 Collections Overview
- 16.3 Type-Wrapper Classes
- 16.4 Autoboxing and Auto-Unboxing
- 16.5 Interface Collection and Class Collections
- 16.6 Lists
  - 16.6.1 ArrayList and Iterator
  - 16.6.2 LinkedList
- 16.7 Collections Methods
  - 16.7.1 Method sort
  - 16.7.2 Method shuffle
  - 16.7.3 Methods reverse, fill, copy, max and min
  - 16.7.4 Method binarySearch
  - 16.7.5 Methods addAll, frequency and disjoint
- 16.8 Class PriorityQueue and Interface Queue
- 16.9 Sets
- 16.10 Maps
- 16.11 Synchronized Collections
- 16.12 Unmodifiable Collections
- 16.13 Abstract Implementations
- 16.14 Java SE 9: Convenience Factory Methods for Immutable Collections
- 16.15 Wrap-Up
- Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

## 16.1 Introduction

In Section 7.16, we introduced the generic ArrayList collection—a dynamically resizable array-like data structure that stores references to objects of a type that you specify when you create the ArrayList. In this chapter, we continue our discussion of the Java collections framework, which contains many other prebuilt generic data-structures.

Some examples of collections are your favorite songs stored on your smartphone or media player, your contacts list, the cards you hold in a card game, the members of your favorite sports team and the courses you take at school.

We discuss the collections-framework interfaces that declare the capabilities of each collection type, various classes that implement these interfaces, methods that process collection objects, and iterators that “walk through” collections.

## Java SE 8

After reading Chapter 17, Lambdas and Streams, you’ll be able to reimplement many of Chapter 16’s examples in a more concise and elegant manner, and in a way that makes them easier to parallelize to improve performance on today’s multi-core systems. In Chapter 23, Concurrency, you’ll learn how to improve performance on multi-core systems using Java’s concurrent collections and parallel stream operations.

## Java SE 9

Section 16.14 introduces Java SE 9’s new convenience factory methods, which help you create small immutable collections that cannot be modified once they’re created.

## 16.2 Collections Overview

A collection is a data structure—actually, an object—that can hold references to other objects. Usually, collections contain references to objects of any type that has the is-a relationship with the collection’s element type. The collections-framework interfaces declare the operations to be performed generically on various types of collections. Figure 16.1 lists some of the collections-framework interfaces. Several implementations of these interfaces are provided within the framework. You may also provide your own implementations.

| Interface | Description |
| --- | --- |
| Collection | The root interface in the collections hierarchy from which interfaces Set, Queue and List are derived. |
| Set | A collection that does not contain duplicates. |
| List | An ordered collection that can contain duplicate elements. |
| Map | A collection that associates keys to values and cannot contain duplicate keys. Map does not derive from Collection. |
| Queue | Typically a first-in, first-out collection that models a waiting line; other orders can be specified. |

Fig. 16.1 | Some collections-framework interfaces.

## Object-Based Collections

The collections-framework classes and interfaces are members of package java.util. In early Java versions, the collections-framework classes stored and manipulated only Object references, enabling you to store any object in a collection, because all classes directly or indirectly derive from class Object. Programs normally need to process specific types of objects. As a result, the Object references obtained from a collection needed to be downcast to an appropriate type to allow the program to process the objects correctly. As we discussed in Chapter 10, downcasting generally should be avoided.

## Generic Collections

To eliminate this problem, the collections framework was enhanced with the generics capabilities that we introduced with generic ArrayLists in Chapter 7 and that we discuss in more detail in Chapter 20, Generic Classes and Methods: A Deeper Look. Generics enable you to specify the exact type that will be stored in a collection and give you the benefits of compile-time type checking—the compiler issues error messages if you use inappropriate types in your collections. Once you specify the type stored in a generic collection, any reference you retrieve from the collection will have that type. This eliminates the need for explicit type casts that can throw ClassCastExceptions if the referenced object is not of the appropriate type. In addition, the generic collections are backward compatible with Java code that was written before generics were introduced.

> **Good Programming Practice 16.1**
> Avoid reinventing the wheel—rather than building your own data structures, use the interfaces and collections from the Java collections framework, which have been carefully tested and tuned to meet most application requirements.

## Choosing a Collection

The documentation for each collection discusses its memory requirements and its methods’ performance characteristics for operations such as adding and removing elements,
