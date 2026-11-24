
## Concatenating strings

You can join strings together using a + sign. This is commonly called string concatenation in nerd-o-rama world. One thing that often catches beginners off-guard is the fact that the computer doesn’t know a “word” from a bologna sandwich. So when you join strings together, it doesn’t automatically put spaces where you’d expect them. For example, in the following code, the full_name is a concatenation of the first three strings.

```
first_name = "Alan"
middle_init = "C"
last_name = "Simpson"
full_name = first_name+middle_init+last_name
print(full_name)
```

Running this code to print the contents of the full_name variable reveals that Python did indeed join them together in one long string:

```
AlanCSimpson
```

There is nothing “wrong” with this output, per se, except that we usually put spaces between words and between parts of a person’s name.

Because Python won’t automatically put in spaces where you think they should go, you’ll have to put them in yourself. The easiest way to represent a single space is by using a pair of quotation marks with one space between them, like this:

```
" "
```

If you forget to put the space between the quotation marks, like this:

```
""
```

... you won’t get a space in your string either. You can, of course, put multiple spaces between the quotation marks if you want multiple spaces in your output, but typically one space is enough. In the following example we put a space between first_name and last_name. We also stuck a period and space after middle_init. When we display the contents of that full_name variable, it looks more like the kind of name we’re used to seeing.

```
first_name = "Alan"
middle_init = "C"
last_name = "Simpson"
full_name = first_name + " " + middle_init + " " + last_name
print(full_name)
```

The output of that code is:

![](img/dcee1ad8be3cf272156328b546ca6285_119_0.png)

## Getting the length of a string

To determine how many characters are in a string, use the built-in `len()` function (short for *length*). The length includes spaces because spaces are characters, each having a length of one. An empty string — that is, a string with nothing in it, not even a space — has a length of zero.

Here are some examples. In the first line we define a variable named `s1` and put an empty string in it (a pair of quotation marks with nothing in between). The `s2` variable gets a space (a pair of quotation marks with a space between). The `s3` variable gets a string with some letters and spaces. Then, three `print()` functions display the length of each string:

```
s1 = ""
s2 = " "
s3 = "A B C"

print(len(s1))
print(len(s2))
print(len(s3))
```

Here is the output from that code, when executed, which makes perfect sense when you understand how `len()` measures the length of strings as the number of characters (including spaces) contained within the string:

```
0
1
5
```

## Working with common string operators

Python offers several operators for working with sequences of data. One weird thing about strings in Python (and in most other programming languages) is that when you’re counting characters, the first character counts as zero, not one. This makes no sense to us humans. But the reasons for doing it that way have to do with what’s most efficient for the way computers work. So even though the string in Figure 1-13 is five characters long, the last character in that string is the number 4, because the first character is number 0. Go figure.

### FIGURE 1-13: Character positions within a string start at zero, not one.

![](img/dcee1ad8be3cf272156328b546ca6285_120_0.png)

### TABLE 1-4 Python Sequence Operators That Work with Strings

| Operator | Purpose |
| :--- | :--- |
| x in s | Returns True if x exists somewhere in string s. |
| x not in s | Returns True if x is not contained within string s. |
| s * n or n * s | Repeats string s n times. |
| s[i] | The ith item of string s where the first character is 0. |
| s[i:j] | A slice from string s beginning with the character at position i through to the character at position j. |
| s[i:j:k] | A slice of s from i to j with step k. |
| min(s) | The smallest (lowest) item of string s. |
| max(s) | The largest (highest) item of string s. |
| s.index(x[, i[, j]]) | The numeric position of the first occurrence of x in string s. The optional i and j let you limit the search to the characters from i to j. |
| s.count(x) | The total number of times string x appears in larger string s. |

Figure 1-14 shows examples of using the string operators. When the output of a print() function doesn't look right, keep in mind two very important facts about strings in Python:

```
>> The first character is always number 0.
>> Every space counts as one character, so don't skip over spaces when counting.
```

![](img/dcee1ad8be3cf272156328b546ca6285_121_0.png)

You may also notice that min(s) returns a blank space, meaning that the blank space character is the lowest character in that string. But what exactly makes the space “lower” than the letter A or the letter a? The simple answer is that the letter’s ASCII number. Every character you can type at your keyboard, and many additional characters, have a number assigned by the American Standard Code for Information Interchange (ASCII).

Figure 1-15 shows a chart with ASCII numbers for many common characters. Spaces and punctuation characters are “lower” than A because they have smaller ASCII numbers. Uppercase letters are “lower” than lowercase letters because they have smaller ASCII numbers. Are you wondering what happened to the characters assigned to numbers 0–31? These numbers have characters too, but they are “control characters” and they are essentially invisible, like when you hold down the Ctrl key and press another key.

Python offers two functions for working with ASCII. The ord() function takes a character as input and returns the ASCII number of that character. For example, print(ord("A")) returns 65, because an uppercase A is character 65 in the ASCII chart. The chr() function does the opposite. You give it a number, and it returns the ASCII character for that number. For example, print(chr(65)) returns A because A is character 65 in the ASCII chart.

| Number | Character | Number | Character | Number | Character |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 32 | (space) | 66 | A | 99 | c |
| 33 | ! | 67 | B | 100 | d |
| 34 | " | 68 | C | 101 | e |
| 35 | # | 69 | D | 102 | f |
| 36 | $ | 70 | E | 103 | g |
| 37 | % | 71 | F | 104 | h |
| 38 | & | 72 | G | 105 | i |
| 39 | ' | 73 | H | 106 | j |
| 40 | ( | 74 | I | 107 | k |
| 41 | ) | 75 | J | 108 | l |
| 42 | * | 76 | K | 109 | m |
| 43 | + | 77 | L | 110 | n |
| 44 | , | 78 | M | 111 | o |
| 45 | - | 79 | N | 112 | p |
| 46 | . | 80 | O | 113 | q |
| 47 | / | 81 | P | 114 | r |
| 48 | 0 | 82 | Q | 115 | s |
| 49 | 1 | 83 | R | 116 | t |
| 50 | 2 | 84 | S | 117 | u |
| 51 | 3 | 85 | T | 118 | v |
| 52 | 4 | 86 | U | 119 | w |
| 53 | 5 | 87 | V | 120 | x |
| 54 | 6 | 88 | W | 121 | y |
| 55 | 7 | 89 | X | 122 | z |
| 56 | 8 | 90 | Y | 123 | { |
| 57 | 9 | 91 | Z | 124 | \| |
| 58 | : | 92 | [ | 125 | } |
| 59 | ; | 93 | \\ | 126 | ~ |
| 60 | < | 94 | ^ | 127 | DEL |
| 61 | = | 95 | _ | 128 | € |
| 62 | > | 96 | \` | 129 | ? |
| 63 | ? | 97 | a | 130 | ? |
| 64 | @ | 98 | b | 131 | ? |

### FIGURE 1-15: ASCII numbers for common characters.

## Manipulating strings with methods

Every string in Python 3 is considered a str object. Yes, that’s pronounced like string object; the str is there to distinguish it as the current, new way of doing things, as opposed to the older method called the string object. It’s just another of those crazy things that seem deliberately confusing. Just remember that in Python 3, str is all about strings of characters.

The str methods (also called string methods) are different from functions in that the syntax is:

```
string.methodname(params)
```

where string is the string you’re analyzing, methodname is the name of a method from Table 1-5, and params refers to any parameters (if required) that you need to pass to the method. The leading s in the first column of Table 1-5 means “any string,” be it a literal string enclosed in quotation marks or the name of a variable that contains a string.
