```
} let $eastern := array:append($countries ("eastern"), "Indonesia") return map:put($countries, "eastern", $eastern)
```

This expression replaces the previous "eastern" entry in our map with a new entry with the same key but our expanded array as its value.

We haven't even touched on all the functions available to work with maps and arrays. There are other functions to remove entries from maps, to check whether certain keys exist, and to get the number of keys in a map, or, in other words, the map's size.9 Similar functions exist for arrays.10 As you integrate maps and arrays into your repertoire, you'll want to become familiar with these functions.

# 7.3 Windowing

In previous chapters, we learned how to use order by and group by clauses in FLWOR expressions to reorder and aggregate information in sequences. But there are times when you'd like to have the ability to detect other patterns in sequences. Like the for clause in FLWOR expressions, the window clause allows you to iterate over sequences. The window clause provides additional tools to help you perform even more fine-grained analyses.

# 7.3.1 Understanding Tuple Streams

To understand properly how windows work, we need to learn about tuple streams, a concept that actually underlies all the FLWOR expressions we have been learning about since chapter five. When you initiate a FLWOR expression with a for or let clause, you are creating a tuple stream.11 A tuple consists of the variables and the values bound to them at each stage of the processing of a FLWOR expression; a tuple stream, in turn, consists of all of the tuples created during the entire FLWOR expression. Tuples and tuple streams are conceptual, not something you actually see when writing queries, but advanced topics like windows implicitly depend on your ability to picture tuple streams.