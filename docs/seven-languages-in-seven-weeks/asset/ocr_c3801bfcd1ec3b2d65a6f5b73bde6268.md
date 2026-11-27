You can see that Erlang is making it very easy to code in this way. Alternatively, we can use the Small function to test lists with all and any. lists:all returns true only if all the items in a list satisfy the filter, like this:

```
15> lists:all(Small, [0, 1, 2]).
true
16> lists:all(Small, [0, 1, 2, 3]).
false
```

Alternatively, lists:any returns true if any of the items in the list satisfies the filter:

```
17> lists:any(Small, [0, 1, 2, 3]).
true
18> lists:any(Small, [3, 4, 5]).
false
```

Let's see what happens with empty lists:

```
19> lists:any(Small, []).
false
20> lists:all(Small, []).
true
```

As you'd expect, all returns true (meaning all of the items present in the list satisfy the filter, though there are no items in the list), and any returns false (meaning no element in the empty list satisfies the filter). In these cases, it doesn't matter what the filter is.

You can also make a list of all the elements at the head of a list that match a filter or discard all the items at the front of a list that satisfy the filter:

```
22> lists:takewhile(Small, Numbers).
[1,2]
23> lists:dropwhile(Small, Numbers).
[3,4]
24> lists:takewhile(Small, [1, 2, 1, 4, 1]).
[1,2,1]
25> lists:dropwhile(Small, [1, 2, 1, 4, 1]).
[4,1]
```

These tests are useful to do things such as process or discard headers of messages. Let's finish this whirlwind with foldl and foldr.

# foldl

I realize that you've seen these concepts before. If you're Neo and you've mastered this part of the matrix, read the basic example and fight on. For some, foldl takes a little while to master, so I'm going to teach it a few different ways.