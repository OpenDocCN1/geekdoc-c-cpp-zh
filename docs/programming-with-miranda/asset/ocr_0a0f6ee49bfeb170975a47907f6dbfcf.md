```
beforestring :: [char] -> [char] -> [char]
beforestring any []
= error "Beforestring: empty string to search"
beforestring bstring (front : rest)
= [ ], if startswith (bstring, front : rest)
where
startswith ([ ], any) = True
startswith (any, [ ]) = False
startswith (front1 : rest1, front2 : rest2)
= (front1 = front2)
& startswith (rest1, rest2)
= front : beforestring bstring rest, otherwise
```

Note that it is not permitted to incorporate type declarations within a where clause.

# Exercise 5.2

The Standard Environment function lines translates a list of characters containing newlines into a list of character lists, by splitting the original at the newline characters, which are deleted from the result. For example, lines applied to:

```
"Programming with Miranda\nby\nClack\nMyers\nand Poon"
```

evaluates to:

```
["Programming with Miranda","by","Clack","Myers","and Poon"]
```

Write this function using a where definition.

```
mylines :: [char]->[[char]]
mylines [] = []
mylines (’\n’ : rest) = [] : mylines rest
mylines (front : rest)
= (front : thisline) : otherlines
where
(thisline : otherlines)
= mylines rest, if rest = []
= [[]], otherwise
|| handle missing ’\n’ on last line
```

The above code uses the induction hypothesis that mylines rest will correctly return a list of strings as required. Thus, in order to return the correct result, all that is necessary is to cons the front element onto the start of the first string returned by the recursive call. There are two base cases, the first of which deals with an empty list (this is the terminating condition), and the second of which returns an appropriate result if the front character in the input string is a newline.