```
const word = 'abracadabra';
```

The greedy pattern /a.+a/ will return the whole string because it is the longest string that matches the pattern of a, followed by numerous characters and finishing with an a:

```
const greedyPattern = /a.+a/;
greedyPattern.exec(word);
<< [ 'abracadabra', index: 0, input: 'abracadabra' ]
```

The lazy pattern /a.+?a/ changes the + modifier to +?. This will only return the string 'abra' as this is the shortest string that matches the pattern a followed by some characters and ending in an a.

```
const lazyPattern = /a.+?a/;
lazyPattern.exec(word);
<< [ 'abra', index: 0, input: 'abracadabra' ]
```

# A Practical Example

If we were looking for PDF files and had a list of filenames, this regular expression could be used to find them (assuming they have a .pdf extension, of course):

```
const pdf = /.*\.pdf$/;
```

This looks for zero or more occurrences of any character, followed by an escaped period, followed by the letters pdf that must come at the end of the string:

```
pdf.test('chapter5.pdf');
<< true
```