
- [6] When should you prefer a span over a pointer? Why?
- [7] How does std::array differ from a built-in array?
- [8] What good is range checking?
- [9] What information do you need to do range checking?
- [10] What good can a not_null do?
- [11] What is a C-style string?
- [12] What is a palindrome?

## Terms

| array | pointer | palindrome | pointer arithmetic |
|---|---|---|---|
| span | array | not-null | C-style string |
| * | & | -> | subscripting |
| [] | strlen() | range error | nullptr dereference |

## Exercises

- [1] Write a function, void to_lower(char* s), that replaces all uppercase characters in the C-style string s with their lowercase equivalents. For example, Hello World becomes hello, world!. Do not use any standard-library function. A C-style string is a zero-terminated array of characters, so if you find a char with the value 0 you are at the end.
- [2] Write a function, char* str_dup(const char*), that copies a C-style string into memory it allocates on the free store. Do not use any standard-library function.
- [3] Write a function, char* find_x(const char* s, const char* x), that finds the first occurrence of the C-style string x in s.
- [4] Write a function, int strcmp(const char* s1, const char* s2), that compares C-style strings. Let it return a negative number if s1 is lexicographically before s2, zero if s1 equals s2, and a positive number if s1 is lexicographically after s2. Do not use any standard-library functions. Do not use subscripting; use the dereference operator + instead.
- [5] Consider what happens if you give your str_dup(), find_x(), and strcmp() a pointer argument that is not a C-style string. Try it! First figure out how to get a char* that doesn't point to a zero-terminated array of characters and then use it (never do this in real – non-experimental – code; it can create havoc). Try it with free-store-allocated and stack-allocated “fake C-style strings.” If the results still look reasonable, turn off debug mode. Redesign and re-implement those three functions so that they take another argument giving the maximum number of elements allowed in argument strings. Then, test that with correct C-style strings and “bad” strings.
- [6] See what happens if you give the standard-library function strlen() a pointer argument that is not a C-style string.
- [7] Write a function, string cat_dot(const char* s1, const char* s2), that concatenates two strings with a dot in between. For example, cat_dot("Niels", "Bohr") will return a string containing Niels.Bohr.

- [8] Write a version of cat_dot() that takes const string& arguments.

- [9] Modify cat_dot() from the previous two exercises to take a string to be used as the separator (rather than dot) as its third argument.

- [10] Write versions of the cat_dot()s from the previous exercises to take C-style strings as arguments and return a free-store-allocated C-style string as the result. Do not use standard-library functions or types in the implementation. Test these functions with several standards. Be sure to free (using delete) all the memory you allocated from free store (using new). Compare the effort involved in this exercise with the effort involved for exercises 5 and 6.

- [11] Rewrite all the functions in §16.5 (palindromes) to use the approach of making a backward copy of the string and then comparing; for example, take "home", generate "emoh", and compare those two strings to see that they are different, so "home" isn't a palindrome.

- [12] Look at the "array solution" to the palindrome problem in §16.5.2. Fix it to deal with long strings by (a) reporting if an input string was too long and (b) allowing an arbitrarily long string. Comment on the complexity of the two versions.

- [13] Implement a version of the game "Hunt the Wumpus." "Hunt the Wumpus" (or just "Wump") is a simple (non-graphical) computer game originally invented by Gregory Yob. The basic premise is that a rather smelly monster lives in a dark cave consisting of connected rooms. Your job is to slay the wumpus using bow and arrow. In addition to the wumpus, the cave has two hazards: bottomless pits and giant bats. If you enter a room with a bottomless pit, it's the end of the game for you. If you enter a room with a bat, the bat picks you up and drops you into another room. If you enter the room with the wumpus or he enters yours, he eats you. When you enter a room, you will be told if a hazard is nearby:
  - "I smell the wumpus": It's in an adjoining room.
  - "I feel a breeze": One of the adjoining rooms is a bottomless pit.
  - "I hear a bat": A giant bat is in an adjoining room.

For your convenience, rooms are numbered. Every room is connected by tunnels to three other rooms. When entering a room, you are told something like "You are in room 12; there are tunnels to rooms 1, 13, and 4; move or shoot?" Possible answers are m13 ("Move to room 13") and s13–4–3 ("Shoot an arrow through rooms 13, 4, and 3"). The range of an arrow is three rooms. At the start of the game, you have five arrows. The snag about shooting is that it wakes up the wumpus and he moves to a room adjoining the one he was in – that could be your room.

Probably the trickiest part of the exercise is to make the cave by selecting which rooms are connected with which other rooms. You'll probably want to use a random number generator (e.g., randint() from PPP_support) to make different runs of the program use different caves and to move around the bats and the wumpus. Hint: Be sure to have a way to produce a debug output of the state of the cave.

## Postscript

Pointers and arrays are ubiquitous in C code and older C++ code. For example, string literals are C-style strings. Thus, we have to understand their use and learn how to avoid their misuses. The standard-library span, array, and not_null address many problems related to range errors and can be used where high-level types, such as vector, cannot be used consistently.

This page intentionally left blank

## Essential Operations

> When someone says
> I want a programming language in which
> I need only say what I wish done,
> give him a lollipop.
> – Alan Perlis

This chapter describes how vectors are copied and accessed through subscripting. To do that, we discuss copying in general and present the essential operations that must be considered for every type: construction, default construction, copy, move, and destruction. Like many types, vector offers comparisons, so we show how to provide operations such as == and <. Finally, we grapple with the problems of changing the size of a vector: why and how?

- §17.1 Introduction
- §17.2 Access to elements
- §17.3 List initialization
- §17.4 Copying and moving
  - Copy constructors; Copy assignments; Copy terminology; Moving
- §17.5 Essential operations
  - Explicit constructors; Debugging constructors and destructors
- §17.6 Other useful operations
  - Comparison operators; Related operators
- §17.7 Remaining Vector problems
- §17.8 Changing size
  - Representation; reserve() and capacity(); resize(); push_back(); Assignment
- §17.9 Our Vector so far

### 17.1 Introduction

To get into the air, a plane has to accelerate along the runway until it moves fast enough to “jump” into the air. While the plane is lumbering along the runway, it is little more than a particularly heavy and awkward truck. Once in the air, it soars to become an altogether different, elegant, and efficient vehicle. It is in its true element.

In this chapter, we are in the middle of a “run” to gather enough programming language features and techniques to get away from the constraints and difficulties of plain computer memory. We want to get to the point where we can program using types that provide exactly the properties we want based on logical needs. To “get there” we have to overcome a number of fundamental constraints related to access to the bare machine, such as the following:

- An object in memory is of fixed size.
- An object in memory is in one specific place.
- The computer provides only a few fundamental operations on such objects (such as copying a word, adding the values from two words, etc.).

Basically, those are the constraints from the built-in types and operations of C++ (as inherited through C from hardware; see PPP2 §22.5.2 and PPP2.Ch27). In Chapter 15, we saw the beginnings of a Vector type that controls all access to its elements and provides us with operations that seem “natural” from the point of view of a user, rather than from the point of view of hardware.

This chapter focuses on the notion of copying. This is an important but rather technical point: What do we mean by copying a nontrivial object? To what extent are the copies independent after a copy operation? What copy operations are there? How do we specify them? And how do they relate to other fundamental operations, such as initialization and cleanup?

Please note that the details of vector are peculiar to vectors and the C++ ways of building new higher-level types from lower-level ones. However, every “higher-level” type (string, vector, list, map, etc.) in every language is somehow built from the same machine primitives and reflects a variety of resolutions to the fundamental problems described here.

### 17.2 Access to elements

The Vector as we left it at the end of Chapter 15 is still woefully incomplete compared to std::vector. In particular, it lacks an elegant way to access its elements. All it had was a pair of get() and set() functions. Code using get() and set() to access elements is rather ugly compared to the usual subscript notation:

```
Vector v(3);
v.set(0,1);
v.set(1,2);
v.set(2,3);
int x = v.get(2);
```

We can do better. The way to get the usual v[i] notation is to define a member function called operator[]. Here is our first (naive) try:
