# Solutions for Chapter 8

# Exercise 8.1

Adapt the wordcount program so that it will work for more than one input file.

```
manywordcount :: [[Char]] -> [Char]
manywordcount filenames
  = lay (map f filenames)
    where
      f name = name ++ ":\t" ++ show (wordcount name)
```

This simple solution invokes wordcount for each of the given filenames; each result is formatted so that it is transformed from a three-tuple to a string using show and then appears after the name of the file, a colon and a tab. The result of map is a list of strings, which lay (a function from the Standard Environment) concatenates as a single string using newline delimiters.

The above example does not give the total for all the files, nor does it return the result numerically. A different solution might only return a three-tuple giving the totals across all the files:

```
manywordcount2 :: [[Char]] -> [Char]
manywordcount2 filenames
  = foldr totals (0,0,0) (map f filenames)
    where
      f name = (wordcount name)
      totals (a,b,c) (t1,t2,t3) = (a+t1, b+t2, c+t3)
```

# Exercise 8.2

Explain why the following code is incorrect:

```
wrongsplit infile
  = first second
    where first = hd inlist
          second = tl inlist
          inlist = readvals infile
```

The code is wrong because Miranda does not know the type of the contents of infile, and so readvals cannot work. Furthermore, because there is no concrete representation of a function, there is no possible way that readvals could create a list of values such that the first item could be treated as a function.