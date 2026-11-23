```
let removeDupesFromOrdered orderedList =
    List.foldBack (fun element noDupes ->
        match noDupes with
        | [] -> [element]
        | (h::..) -> if element = h then noDupes
                     else element :: noDupes)
    orderedList []
> removeDupesFromOrdered [0; 1; 1; 2; 3; 4; 5; 5; 6];
val it : int list = [0; 1; 2; 3; 4; 5; 6]
```

What if you want to ensure that only a sorted list could be passed in to your function? In C# this would likely mean inheriting from ReadOnlyCollection and perhaps adding an extension method to list which returned a new sorted instance. However, this would mean writing a significant amount of code and, as constructors are not inherited, potentially updating that code with each additional .NET framework release.

However, in F# you can leverage the discriminated union feature and do the same thing with significantly less code, in a similar way to how the option type is implemented.

```
type OrderedList<'a> = | OrderedList of 'a list
let toOrderedList list = OrderedList(List.sort list)
let toList (OrderedList orderedList) = orderedList
```

![](bbox=[0.04, 0.43, 0.09, 0.5])

```
let removeDuplicatesFromOrderedList (orderedList: OrderedList<'a>) =
    let removeDupes list =
        List.foldBack (fun element noDupes ->
            match noDupes with
            | [] -> [element]
            | (h::..) -> if element = h then noDupes
                         else element :: noDupes)
        list
    match orderedList with
    | OrderedList list -> OrderedList(removeDupes list)
```

Code snippet OrderedList.fs

As you can see here, you can no longer use normal lists with this version of the removeDuplicates.

```
removeDuplicatesFromOrderedList [0; 1; 1; 2; 2; 3]
error FS0001: This expression was expected to have type
OrderedPropertyList<'a>
but here has type
'b list
```

To use this function you now must wrap your list to encode in the type system that it is ordered.

```
> let orderedList = toOrderedList [0; 1; 1; 2; 2; 3]
val orderedList : OrderedList<int> = OrderedList [0; 1; 1; 2; 2; 3]
> removeDupesFromOrderedList orderedList
val it : OrderedList<int> = OrderedList [0; 1; 2; 3]
```