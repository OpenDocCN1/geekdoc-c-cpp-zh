The output of this program is as follows:

```
Original string: '<body><h1>Header</h1><p>Some text</p></body>'
New string : '<body>H1Header and PSome text</body>'
```

The regex_replace() algorithm accepts a number of flags that can be used to manipulate how it is working. The most important flags are given in the following table:

| FLAG | DESCRIPTION |
| :--- | :--- |
| format_default | The default is to replace all occurrences of the pattern, and to also copy everything that does not match the pattern to the result string. |
| format_no_copy | Replace all occurrences of the pattern, but do not copy anything that does not match the pattern to the result string. |
| format_first_only | Replace only the first occurrence of the pattern. |

The following example modifies the previous code to use the format_no_copy flag:

```
const string str("<body><h1>Header</h1><p>Some text</p></body>");
regex r("<h1>(.*)</h1><p>(<p>*</p>");
const string format("<H1$1 and P$2>");
string result = regex_replace(str, r, format,
                              regex_constants::format_no_copy);
cout << "Original string: " << str << " " << endl;
cout << "New string : " << result << " " << endl;
Code snippet from RegularExpressions/regex_replace_2.cpp
```

The output is as follows. Compare this with the output of the previous version.

```
Original string: '<body><h1>Header</h1><p>Some text</p></body>'
New string : 'H1Header and PSome text'
```

Another example is to get an input string and replace each word boundary with a newline so that the target string contains only one word per line. The following example demonstrates this without using any loops to process a given string. The code first creates a regular expression that matches individual words. When a match is found it is replaced by $1\n where $1 will be replaced with the matched word. Note also the use of the format_no_copy flag to prevent copying whitespace from the source string to the result string:

```
regex reg("((\\w)+)");
const string format("$1\n");
while (true) (
cout << "Enter a string to split over multiple lines (q=quit) : ";
string str;
```