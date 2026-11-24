Of course, this is still “wishful thinking” in that, at the line noted, the code is still illegal C. However, consider this data type as an abstract definition of what it means to be a CharList as a set, and then it actually makes sense, giving the following recursive equation for a CharList:

```
CharList = {nothing} < char 3 CharList
```

where < is union and 3 is Cartesian product. In Section 6.2.1, we described how BNF rules could be interpreted as recursive set equations that define a set by taking the smallest solution (or least fixed point). The current situation is entirely analogous, and one can show that the least fixed point solution of the preceding equation is:

```
{nothing} < char < (char 3 char) < (char 3 char 3 char) < ...
```

That is, a list is either the empty list or a list consisting of one character or a list consisting of two characters, and so on; see Exercise 8.7. Indeed, ML allows the definition of CharList to be written virtually the same as the above illegal C:

```
datatype CharList = EmptyCharList | CharListNode of char * CharList ;
```

Why is this still illegal C? The answer lies in C’s data allocation strategy, which requires that each data type have a fixed maximum size determined at translation time. Unfortunately, a variable of type CharList has no fixed size and cannot be allocated prior to execution. This is an insurmountable obstacle to defining such a data type in a language without a fully dynamic runtime environment; see Chapter 10. The solution adopted in most imperative languages is to use pointers to allow manual dynamic allocation. Thus, in C, the direct use of recursion in type declarations is prohibited, but indirect recursive declarations through pointers is allowed, as in the following (now legal) C declarations:

```
struct CharListNode{
    char data;
    struct CharListNode* next; /* now legal */
};
typedef struct CharListNode* CharList;
```

With these declarations, each individual element in a CharListNode now has a fixed size, and they can be strung together to form a list of arbitrary size. Note that a union is no longer necessary, because we represent the empty list with a null pointer (the special address 0 in C). Nonempty CharLists are constructed using manual allocation. For example, the list containing the single character ‘a’ can be constructed as follows: