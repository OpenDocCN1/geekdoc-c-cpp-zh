
```
pattern.exec('joke');
<< null

pattern.exec('joking');
<< [ 'joking', index: 0, input: 'joking' ]
```

## Basic Regular Expressions

At the most basic level, a regular expression will just be a string of characters, so the following will match the string "JavaScript":

```
const pattern = /JavaScript/;
<< /JavaScript/
```

## Character Groups

Groups of characters can be placed together inside square brackets. This character group represents any one of the characters inside the brackets. For example, the following regular expression matches any vowel:

```
const vowels = /[aeiou]/
<< /[aeiou]/
```

A sequence of characters can also be represented by placing a dash [-] between the first and last characters; for example, all the uppercase letters can be represented as:

```
/[A-Z]/
```

The digits 0-9 can be represented as:

```
/[0-9]/
```

If a ^ character is placed at the start of the sequence of characters with the brackets, it negates the sequence, so the following regular expression represents any character that is *not* a capital letter:

```
/[^A-Z]/
```

These groups can be combined with letters to make a more complex pattern. For example, the following regular expression represents the letter J (lowercase or capital) followed by a vowel, followed by a lowercase v, followed by a vowel:

```
pattern = /[Jj][aeiou]v[aeiou]/;
<< /[Jj][aeiou]v[aeiou]/

pattern.test('JavaScript');
<< true

pattern.test('jive');
<< true

pattern.test('hello');
<< false
```

## Regular Expression Properties

Regular expressions are objects, and have the following properties:

- The global property makes the pattern return all matches. By default, the pattern only looks for the first occurrence of a match.

- The ignoreCase property makes the pattern case-insensitive. By default, they are case sensitive.

- The multiline property makes the pattern multiline. By default, a pattern will stop at the end of a line.

The following flags can be placed after a regular expression literal to change the default properties:

- g sets the global property to true

- i sets the ignoreCase property to true

- m sets the multiline property to true

For example, the following regular expression will match "JavaScript" or "Javascript" because the ignoreCase property is set to true:

```
pattern = /java/i
<< /java/i

pattern.test('JavaScript');
<< true
```

These properties can be checked using the dot notation, but cannot be updated once the regular expression has been created, as can be seen in the following example:

```
pattern = /java/i
<< /java/i

pattern.ignoreCase // checking it is true
<< true

pattern.ignoreCase = false // this won't work
<< false

pattern.ignoreCase // has it changed? Nope!
<< true
```

The only way to change the ignoreCase property to false is to redefine the regular expression:

```
pattern = /java/
<< /java/
```

## Special Characters

In a regular expression, there are a number of characters that have a special meaning, commonly known as metacharacters:

- . matches any character, except line breaks

- \w matches any word character, and is equivalent to [A-Za-z0-9_]

- \W matches any non-word character, and is equivalent to [^A-Za-z0-9_]

- \d matches any digit character, and is equivalent to [0-9]

- \D matches any non-digit character, and is equivalent to [^0-9]

- \s matches any whitespace character, and is equivalent to [ \t\r\n\f]

- \S matches any non-whitespace character, and is equivalent to [^ \t\r\n\f]

## Modifiers

Modifiers can be placed after a token to deal with multiple occurrences of that token:

- ? makes the preceding token in the regular expression optional

- * matches one or more occurrences of the preceding token

- + matches one or more occurrences of the preceding token

- {n} matches n occurrences of the preceding token

- {n,} matches at least n occurrences of the pattern

- {,m} matches at most m occurrences of the preceding token

- {n,m} matches at least n and at most m occurrences of the preceding token

- ^ marks the position immediately before the first character in the string

- $ marks the position immediately after the last character in the string

Any special characters or modifiers can be escaped using a backslash. So if you wanted to match a question mark, ?, you would need to use the regular expression /\?/.

For example, the following regular expression will match anything that starts with J followed by one or more vowels, then any letters or numbers ending in ing:

```
pattern = /J[aeiou]+\w+ing$/
<< /J[aeiou]+\w+ing/
```

As we can see, it now matches the words 'Joking' and 'Jeering':

```
pattern.test('Joking');
<< true

pattern.test('Jeering');
<< true
```

## Greedy and Lazy Modifiers

All the modifiers above are greedy, which means they will match the longest possible string. They can be made into lazy modifiers that match the shortest possible string by adding an extra ? after the modifier.

For example, consider the string abracadabra:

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

## A Practical Example

If we were looking for PDF files and had a list of filenames, this regular expression could be used to find them (assuming they have a .pdf extension, of course):

```
const pdf = /.*\.pdf$/;
```

This looks for zero or more occurrences of any character, followed by an escaped period, followed by the letters pdf that must come at the end of the string:

```
pdf.test('chapter5.pdf');
<< true
```

```
pdf.test('report.doc');
<< false
```

## String Methods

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

```
"I'm learning JavaScript".search(/java/i);
<< 13
```

It returns -1 if there is no match:

```
"I'm learning JavaScript".search(/ruby/i);
<< -1
```

The replace() method replaces any matches with another string. The following example will replace all vowels with a '*' character:

```
'JavaScript'.replace(/[aeiou]/ig, '*');
<< 'J*v*Scr*pt'
```

## Matched Groups

Sub-patterns can be created inside a regular expression by placing them inside parentheses. These are known as capturing groups. Any matches to these will then be stored in an array of matches.

Each capturing group is numbered according to the position it appears in the pattern. For example, the first capturing group will be numbered 1, and the second 2, etc. The matches will also be stored in special predefined variables $1, $2 etc.

To demonstrate this, here's an example that searches a string and replaces any HTML anchor tags with Markdown^9 notation:

```
const link = "<a href='https://www.sitepoint.com'
title='Oh Yeah!'>Awesome Web Resources</a>"
const mdLink = link.replace(/<a
```

9. https://daringfireball.net/projects/markdown/
