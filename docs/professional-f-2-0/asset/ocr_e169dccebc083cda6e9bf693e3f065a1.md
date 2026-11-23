time an element is evaluated from the previous to the current application. This is what is meant by "threading an accumulator."

# reduce

At the heart of reduce is a simple idea: take a collection of elements and boil it down to a single instance of the same type. Among other things, it is quite useful for comparing or summing collection elements.

Application of reduce is done by passing in a reduction function and a collection. For the initial element evaluation, the first two collection elements are passed into the reduction function. After that, the current element and the accumulator are passed. This is done in left-to-right order over the entire collection. When all elements have been visited, the accumulator is returned.

```
> let friends = ["Sally"; "Donny"; "Jay"; "Johnny";
>             "Josephine"; "Jose"]
val friends : string list =
  ["Sally"; "Donny"; "Jay"; "Johnny"; "Josephine"; "Jose"]
> let longestName =
    List.reduce
    (fun longest: string (this:string) ->
     if longest.Length >> this.Length then longest else this)
    friends;
val longestName : string = "Josephine"
```

In this example, the accumulator is the longest name found so far. For each element, the length of the current longest name is compared with the length of the current element, and the larger of the two is then returned. Each element in the collection is tested in this way. After all elements have been tested, the accumulator will contain the longest string in the list. This accumulator is what is finally returned.

In some cases it is beneficial to perform your reduce starting with the right side of the collection instead of the left. In these cases you can use reduceBack. This is a variation on reduce that performs the same operation except in the reverse order. Functionally, it is the equivalent of first reversing your collection and then performing a normal reduce.

```
> let longestName =
    List.reduceBack
    (fun (this: string) (longest:string) ->
     if longest.Length >> this.Length then longest else this)
    friends;
val longestName : string = "Josephine"
```

Note that with reduceBack the order of the reduction function is reversed. The second argument is the accumulator and not the first. This difference is to reflect the order in which you are traversing the collection.