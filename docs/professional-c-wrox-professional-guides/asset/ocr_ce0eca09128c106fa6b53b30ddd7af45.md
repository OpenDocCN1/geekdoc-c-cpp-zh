```
regex_constants::match_default);

template <class traits, class charT, class ST, class SA>
basic_string<charT, ST, SA>
regex_replace(const basic_string<charT, ST, SA>& s,
             const basic_regex<charT, traits>& e,
             const charT* fmt,
             regex_constants::match_flag_type flags =
             regex_constants::match_default);

template <class traits, class charT, class ST, class SA>
basic_string<charT>
regex_replace(const charT* s,
             const basic_regex<charT, traits>& e,
             const basic_string<charT, ST, SA>& fmt,
             regex_constants::match_flag_type flags =
             regex_constants::match_default);

template <class traits, class charT>
basic_string<charT>
regex_replace(const charT* s,
             const basic_regex<charT, traits>& e,
             const charT* fmt,
             regex_constants::match_flag_type flags =
             regex_constants::match_default);
```

# regex_replace() Examples

As a first example, take the source HTML string <body><h1>Header</h1><p>Some text</p></body> and the regular expression <h1>(.*)</h1><p>(.*)</p>. The following table shows the different escape sequences and with what they will be replaced with:

| ESCAPE SEQUENCE | REPLACED WITH |
|---|---|
| $1 | Header |
| $2 | Some text |
| $& | <h1>Header</h1><p>Some text</p> |
| $` | <body> |
| $' | </body> |

The following code demonstrates the use of regex_replace():

```
const string str("<body><h1>Header</h1><p>Some text</p></body>");
regex r("<h1>(.*)</h1><p>(.*)</p>");
const string format("H$1 and S$2");
cout << "Original string : " << str << "\n";
string result = regex_replace(str, r, format);
cout << "New string : " << result << "\n";
```

![](bbox=[0.11, 0.82, 0.16, 0.88])