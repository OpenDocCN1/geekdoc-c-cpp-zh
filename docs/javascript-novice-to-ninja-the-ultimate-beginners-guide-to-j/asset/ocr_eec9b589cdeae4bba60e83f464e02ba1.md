```
pdf.test('report.doc');
<< false
```

# String Methods

There are a number of string methods that accept regular expressions as a parameter.

The split() method we saw in Chapter 2 can also accept a regular expression that's used to split a string into the separate elements of an array. The following example uses a regular expression to split a string every time there are one or more occurrences of a whitespace character:

```
'Hello World!'.split(/\s+/); //
<< ['Hello', 'World!']
```

The match() method returns an array of all the matches. By default, only the first is returned:

```
'JavaScript'.match(/[aeiou]/); // return the first vowel
<< ['a']
```

We can use the g flag to return all the matches:

```
'JavaScript'.match(/[aeiou]/g); // return an array of all
the vowels
<< ['a', 'a', 'i']
```

The search() method returns the position of the first match: