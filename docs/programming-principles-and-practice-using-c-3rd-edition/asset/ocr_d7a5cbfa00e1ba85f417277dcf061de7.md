Let's look at a concrete example: words["sultan"]. If we have not seen the string "sultan" before, "sultan" will be entered into words with the default value for an int, which is 0. Now, words has an entry ("sultan",0). It follows that if we haven't seen "sultan" before, ++words["sultan"] will associate the value 1 with the string "sultan".

Now look again at the program: ++words[s] takes every "word" we get from input and increases its value by one. The first time a new word is seen, it gets the value 1. Now the meaning of the loop is clear:

```
for (string s; cin>>s; )
++words[s];
```

```
// note: words is subscripted by a string
```

This reads every (whitespace-separated) word on input and computes the number of occurrences for each. Now all we have to do is to produce the output. We can iterate through a map, just like any other STL container. The elements of a map<string,int> are of type pair<string,int>. The first member of a pair is called first and the second member second (§20.2.2):

```
for (const pair<string,int>& p : words)
```

```
cout << p.first << ": " << p.second << '\n';
```

As a test, we can feed the opening statements of the first edition of The C++ Programming Language (TC++PL) to our program:

> "C++ is a general purpose programming language designed to make programming more enjoyable for the serious programmer. Except for minor details, C++ is a superset of the C programming language. In addition to the facilities provided by C, C++ provides flexible and efficient facilities for defining new types."

We get the output

```
C: 1
C++: 3
C;: 1
Except: 1
In: 1
a: 2
addition: 1
and: 1
by: 1
defining: 1
designed: 1
details,: 1
efficient: 1
enjoyable: 1
facilities: 2
flexible: 1
for: 3
general: 1
is: 2
language: 1
language.: 1
make: 1
```