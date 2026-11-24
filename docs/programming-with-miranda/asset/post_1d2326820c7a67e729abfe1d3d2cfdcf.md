
## Properties of append

Two properties of ++ are worth noting:

- 1. The operator ++ could associate from the left or from the right and produce the same result. An advantage here is that expressions involving ++ do not require bracketing.
- 2. The operator ++ is not a constructor because it cannot provide a unique representation for a list. This is demonstrated by the fact that the comparison:

```
["A","A"] = firstList ++ secondList
```

could be satisfied either by both firstList and secondList having the values ["A"] or by one of them having the value [] and the other having the value ["A","A"].

Theoretically ++ is unnecessary since it can be defined in terms of : (as shown in Section 3.7.2). Nevertheless, it is provided as a built-in operator because it is such a frequent programming requirement.

## 3.2.2 List deconstruction

Miranda provides two polymorphic functions to extract items from a list, called hd and tl.3

The function hd (pronounced “head”) operates on a list to select its first element (that is, it “opens the box” and extracts the data item). The type of hd is therefore:

```
[*]->*
```

Examples:

```
Miranda hd [1]
1
Miranda hd [1,2,3,4]
1
Miranda hd ["Schoenfinkel","male","mathematician"]
Schoenfinkel
Miranda hd [[1,2,3],[8,9]]
[1,2,3]
Miranda hd [(1,2),(7,-1),(0,0)]
(1,2)
```

3 Section 3.4 shows how easily they could be defined if they were not already provided.

The function tl (pronounced “tail”) is complementary to hd in that it operates on a list to yield that list with its first element removed (that is, it “opens the box” and extracts the inner box). The type of tl is therefore:

```
[*]->[*]
```

Thus, if tl is applied to a value of type [num] then it will return a value of type [num] (even if the resulting list is []).

Examples:

```
Miranda tl [1,2,3,4]
[2,3,4]
```

```
Miranda tl ["Schoenfinkel","male","mathematician"]
["male","mathematician"]
```

```
Miranda tl [[1,2,3],[8,9]]
[[8,9]]
```

```
Miranda tl [(1,2),(7,-1),(0,0)]
[(7,-1),(0,0)]
```

```
Miranda (tl [1])
[]
```

```
Miranda (tl [1]) ::
[num]
```

### The relationship between hd, tl and :

Both hd and tl give rise to errors when applied to empty lists:

```
Miranda hd []
program error: hd []
```

```
Miranda tl []
program error: tl []
```

Thus, when programming with lists, it is necessary to use either a guard or pattern matching to avoid such errors. This test often arises as a natural consequence of the fact that the empty list is the terminating condition for functions that are defined recursively over a list (as shown later in this chapter).

Apart from the case of the empty list, hd and tl and : are related in such a way that for any list:

```
(hd anylist) : (tl anylist) = anylist
```

**Exercise 3.3**
Miranda adopts the view that it is meaningless to attempt to extract something from nothing; generating an error seems a reasonable treatment for such an attempt. What would be the consequences if hd and tl were to evaluate to [] when applied to an empty list?

## 3.2.3 Other list operators

A number of other operators are provided for list manipulation. Three of these operators are familiar, being congruent to the string manipulation operators introduced in Chapter 1. These are: -- (list subtraction), # (list length) and ! (list indexing). For example:

```
Miranda ['c','a','t'] -- ['a']
ct

Miranda # [345,2,34]
3

Miranda ["chris", "colin", "ellen"] ! 0
chris
```

The other list operators are: “dotdot” notation, which is used as an abbreviation for lists representing a series of numbers, presented below; and “list comprehension”, discussed in Chapter 5, which provides a tool for intensionally specifying the contents of a list through calculation (rather than extensionally stating each element).

## 3.2.4 Dotdot notation

The simplest form of “dotdot” notation is to place two numbers in a list (using the aggregate format), separated by two dots as follows:

```
Miranda [1..4]
[1,2,3,4]
```

The above example shows that Miranda responds by “filling in” the missing numbers between the first and the last. This abbreviated form may only be used for ascending lists—if a descending list is specified, the system returns the empty list. However, negative numbers may be specified:

```
Miranda [4..1]
[]
```

```
Miranda [-2..2]
[-2,-1,0,1,2]
```

```
Miranda [-2..-4]
[]
```

Lists of numbers which form an arithmetic series are also allowed. If the first number is followed by a comma and a second number (before the two dots) then this will specify the interval between each number in the series:

```
Miranda [1,3..9]
[1,3,5,7,9]
```

```
Miranda [-2,0..10]
[-2,0,2,4,6,8,10]
```

```
Miranda [1,7..49]
[1,7,13,19,25,31,37,43,49]
```

```
Miranda [1.1,1.2..2.4]
[1.1,1.2,1.3,1.4,1.5,1.6,1.7,1.8,1.9,2.0,2.1,2.2,2.3,2.4]
```

If the last number does not belong in the sequence then the list will stop before exceeding the last number:

```
Miranda [1,3..10]
[1,3,5,7,9]
```

With this second form of “dotdot” abbreviation, it is also possible to define descending sequences:

```
Miranda [3,1..-5]
[3,1,-1,-3,-5]
```

```
Miranda [3,1..-8]
[3,1,-1,-3,-5,-7]
```

```
Miranda hd (tl (tl (tl [3,1..-5])))
-3
```

## 3.3 Lists and other aggregate types

This section briefly looks at the relationship between lists and the other Miranda aggregate types: strings and tuples.

### Lists and strings

Strings and lists of strings are semantically related, since they both represent a sequence of characters. In fact, the string double-quote notation is just a convenient shorthand for a list of characters, as seen by the type indication for a string:

```
Miranda "sample" ::
[char]
```

This explains why all of the Miranda list operators work on both strings and lists. Notice that the above sample string could equally well have been written:

```
Miranda ('s' : 'a' : 'm' : 'p' : 'l' : 'e' : []) ::
[char]
```

or

```
Miranda ['s','a','m','p','l','e'] ::
[char]
```

### Exercise 3.4

At first sight it would appear that show can be bypassed by defining a function that quotes its numeric parameter:

```
numbertostring :: num -> [char]
numbertostring n = "n"
```

Explain what the above function actually does.

### Lists and tuples

It can be seen that lists and tuples are similar in that they are both aggregate data structures (that is, they collect together many data elements). However, they differ in three ways:

- 1. Their types: all the items in a list must be of the same type, whereas tuple elements may be of differing types. However, lists and tuples can mix; it is legal to have tuples with list components and vice versa. In the latter case, it is necessary to ensure that the tuple elements of the list are of the same length and have the same component types.

```
wrong_list = [(1,2,3), (True,False)]
```

type error in definition of wrong_list
cannot cons (num,num,num) to [(bool,bool)]

```
good_tuple = ([1,2,3], [True,False])
good_list = [(12,"June",1752), (13,"March",1066)]
```

- 2. A list is a recursively defined type (it is defined in terms of itself), and therefore the type contains no information about the number of elements in the list. By contrast, a tuple is not recursively defined and the type of a tuple determines exactly how many elements it will contain. It is for this reason that lists may be constructed incrementally, whilst tuples may not.

- 3. Equality testing: tuple comparison can only be made against tuples of the same composite type and hence the same number of components, whereas lists of any length may be compared.

Comparing tuples:

```
Miranda (1,2,3) = (1,2)
type error in expression
cannot unify (num,num) with (num,num,num)
```

Comparing lists:

```
Miranda [1,2,3] = [1,2]
False
```

## 3.4 Simple functions using lists

Functions over lists may be defined in the same manner as all other functions; they can be recursive, polymorphic and use pattern matching. The nature of recursive, and especially polymorphic recursive, functions is dealt with in later sections; this section overviews the use of pattern matching on lists. There are four things that can appear in function patterns involving lists:

- 1. Formal parameters—which can be substituted by any actual value.

4 See Chapter 6 for ways of creating a new type of list which may have elements of different underlying types.
