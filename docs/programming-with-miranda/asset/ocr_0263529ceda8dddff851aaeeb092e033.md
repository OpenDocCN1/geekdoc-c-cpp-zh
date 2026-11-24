```
```
Miranda [(1,2),(3,1),(6,5)] ::
[(num,num)]

Miranda [(1],[2,2,2]] ::
[[num]]
```
```

# Illegal lists

All the elements of a list *must* have the same type; the Miranda system will detect any attempt to define a list of mixed types. All of the following examples within the script file are therefore illegal:

```
```
wrong1 = [1, "1" ]
wrong2 = (1, [1] ]
wrong3 = [1, (1, 1) ]
wrong4 = (1, [ ] ]
```
```

In each case the first element of the list is a number and so, on exit from the editor, the Miranda type checker expects all the other elements of the list to be numbers as well:

```
```
type error in definition of wrong4
(line 4 of "script.m") cannot cons num to [[*]]
type error in definition of wrong3
(line 3 of "script.m") cannot cons num to [(num,num)]
type error in definition of wrong2
(line 2 of "script.m") cannot cons num to [[num]]
type error in definition of wrong1
(line 1 of "script.m") cannot cons num to [[char]]
```
```

The meaning of “cons” will be explained below.

# 3.1.2 The empty list—[]

The empty list is represented by the characters []. Recursive functions which operate on lists will successively deconstruct each smaller “box” in the list structure and will converge on the empty list []. However, it is important that such a function should not attempt to deconstruct [] since this would give an error.

The value [] is used as the starting point for constructing a list of any type; thus, [] must have the polytype [*]. For example, when [] is used to create a list of numbers it adopts the type [num], but when it is used to create a list of Booleans it adopts the type [bool]. Notice that [] is a data item which can itself appear in lists; both of the following values have type [[*]]: