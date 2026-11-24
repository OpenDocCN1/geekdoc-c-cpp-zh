2. The front of the list is not greater than the new item, and so it is necessary to place the new item somewhere in the rest of the sorted list. The inductive hypothesis is to assume that `insert` works correctly for the smaller list `rest`. The inductive step is to use this assumption to form the general function body so that `insert` will work correctly for the larger list (`front` : `rest`). This gives:

```
front : insert (item, rest)
```

Note that if the new item is larger than any existing list member then eventually the rest of the list will converge towards []; this has already been covered in the base case.

Piecing all this together gives:

```
nlist == [num]

insert :: (num, nlist) -> nlist
insert (item, []) 
  = [item]
insert (item, front : rest)
  = item : front : rest, if item <= front
  = front : insert (item, rest), otherwise
```

# Insertion sort limitations

This sorting algorithm is not particularly efficient, nor is it very general (it will only sort numbers in ascending order). Chapter 4 presents a more general purpose version that will sort a list of any type in any order. Chapter 5 presents a more elegant algorithm known as quicksort.

# 3.7.4 Lazy evaluation of lists

When a function is applied to a data structure, it only evaluates that data structure as far as is necessary in order to produce the required result. This is similar to the behaviour of the built-in operators for logical conjunction (&) and logical disjunction (\/). For example, applying the function hd to the list [1,2,3] only requires the value of the first item in the list. If the following items were not yet fully evaluated, for example if the list were [1,(1 + 1),(1 + 1 + 1)], then evaluating hd [1,(1 + 1),(1 + 1 + 1)] would not cause the additions to be done. The following Miranda session illustrates this behaviour: