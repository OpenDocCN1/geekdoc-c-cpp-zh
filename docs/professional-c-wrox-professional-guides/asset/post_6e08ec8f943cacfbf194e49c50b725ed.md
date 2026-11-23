
## Back References

Back references allow you to reference a captured group inside the regular expression itself. \n refers to the n-th captured group. The 0-th capture group is equal to the complete match. For example the regular expression ^(\d+)-.*-\1$ matches a string that has the following format:

- The beginning of the string ^
- followed by one or more digits captured in a capture group (\d+)
- followed by a dash -
- followed by zero or more characters .*
- followed by another dash -
- followed by exactly the same digits captured by the first capture group \1
- followed by the end of the string $

This regular expression will match 123-abc-123, 1234-a-1234, and so on but will not match 123-abc-1234, 123-abc-321, and so on.

## Regular Expressions and Raw String Literals

As seen in the preceding sections, regular expressions often use special characters that should be escaped in normal C++ string literals. For example, if you write \d in a regular expression it will match any digit. However, since \ is a special character in C++, you need to escape it in your regular expression string literal as \\d, otherwise your C++ compiler will try to interpret the \d. It can get more complicated if you want your regular expression to match a single back-slash character \. Because \ is a special character in the regular expression syntax itself, you need to escape it as \\. The \ character is also a special character in C++ string literals, so you need to escape it in your C++ string literal, resulting in \\\\.

You can use the new C++11 raw string literals to make complicated regular expression easier to read in your C++ source code. Raw string literals are explained earlier in this chapter. For example take the following regular expression:

```
( \\|\n|\r|\\)
```

This regular expression searches for spaces, newlines, form feeds, and back slashes. As you can see, you need a lot of escape characters. Using raw string literals, this can be replaced with the following more readable regular expression:

```
R"(( \n|\r|\)))"
```

The raw string literal starts with R"( and ends with )". Everything in between is the regular expression. Of course we still need a double back slash at the end because the back slash needs to be escaped in the regular expression itself.

This concludes a brief description of the ECMAScript grammar. The following section starts with actually using regular expressions in your C++11 code.

## The regex Library

Everything for the C++11 regular expression library is in the <regex> header file and in the std namespace. The basic templated types defined by the regular expression library are:

- basic_regex: An object representing a specific regular expression.
- match_results: A sub-string that matched a regular expression, including all the captured groups. It is a collection of sub_matches.
- sub_match: An iterator pair representing a specific matched capture group.

The library provides three key algorithms: regex_match(), regex_search() and regex_replace(). These are explained in later sections. All of these algorithms have different versions that allow you to specify the source string as an STL string, a character array, or as a begin and end iterator pair. The iterators can be any of the following:

- const char*
- const wchar_t*
- string::const_iterator
- wstring::const_iterator

In fact, any iterator that behaves as a bidirectional iterator can be used. Iterators are discussed in detail in Chapter 12.

The library also defines regular expression iterators, which are very important if you want to find all occurrences of a pattern in a source string as you will see in a later section. There are two templated regular expression iterators defined:

- regex_iterator: iterates over all the occurrences of a pattern in a source string
- regex_token_iterator: iterates over all the capture groups of all occurrences of a pattern in a source string

To make the library easier to use, the standard defines a number of typedefs for the preceding templates:

```
typedef basic_regex<char>        regex;
typedef basic_regex<wchar_t>     wregex;

typedef sub_match<const char*>           csub_match;
typedef sub_match<const wchar_t*>        wcsub_match;
typedef sub_match<string::const_iterator> ssub_match;
typedef sub_match<wstring::const_iterator> wssub_match;

typedef match_results<const char*>       cmatch;
typedef match_results<const wchar_t*>    wcmatch;
typedef match_results<string::const_iterator> smatch;
typedef match_results<wstring::const_iterator> wsmatch;

typedef regex_iterator<const char*>      cregex_iterator;
typedef regex_iterator<const wchar_t*>   wcregex_iterator;
typedef regex_iterator<string::const_iterator> sregex_iterator;
typedef regex_iterator<wstring::const_iterator> wsregex_iterator;

typedef regex_token_iterator<const char*> cregex_token_iterator;
typedef regex_token_iterator<const wchar_t*> wcregex_token_iterator;
typedef regex_token_iterator<string::const_iterator> sregex_token_iterator;
typedef regex_token_iterator<wstring::const_iterator> wsregex_token_iterator;
```

The following sections explain the regex_match(), regex_search() and regex_replace() algorithms and the regex_iterator and regex_token_iterator.

## regex_match()

The regex_match() algorithm can be used to compare a given source string with a regular expression pattern and will return true if the pattern matches the entire source string, false otherwise. It is very easy to use. There are six versions of the regex_match() algorithm accepting different kinds of arguments:

```cpp
template <class BidirectionalIterator, class Allocator, class charT, class traits>
bool regex_match(BidirectionalIterator first,
                 BidirectionalIterator last,
                 match_results<BidirectionalIterator, Allocator>& m,
                 const basic_regex<charT, traits>& e,
                 regex_constants::match_flag_type flags =
                 regex_constants::match_default);

template <class BidirectionalIterator, class charT, class traits>
bool regex_match(BidirectionalIterator first,
                 BidirectionalIterator last,
                 const basic_regex<charT, traits>& e,
                 regex_constants::match_flag_type flags =
                 match_default);

template <class charT, class Allocator, class traits>
bool regex_match(const charT* str,
                 match_results<const charT*, Allocator>& m,
                 const basic_regex<charT, traits>& e,
                 regex_constants::match_flag_type flags =
                 match_default);

template <class ST, class SA, class Allocator, class charT, class traits>
bool regex_match(const basic_string<charT, ST, SA>& s,
                 match_results<basic_string<charT, ST, SA>::const_iterator, Allocator>& m,
                 const basic_regex<charT, traits>& e,
                 regex_constants::match_flag_type flags =
                 match_default);

template <class charT, class traits>
bool regex_match(const charT* str,
                 const basic_regex<charT, traits>& e,
                 regex_constants::match_flag_type flags =
                 regex_constants::match_default);

template <class ST, class SA, class charT, class traits>
bool regex_match(const basic_string<charT, ST, SA>& s,
                 const basic_regex<charT, traits>& e,
                 regex_constants::match_flag_type flags =
                 regex_constants::match_default);
```

Some of them accept a start and end iterator into a source string where pattern matching should start and end; others accept a simple string or a character array as source. All of them require a basic_regex as one of their arguments, which represents the regular expression. All variations return true when the entire source string matches the pattern, false otherwise; and all accept a combination of flags to specify options for the matching algorithm. In most cases this can be left as match_default. Consult the Standard Library Reference resource on the website for more details.

Both regex_match() and regex_search() described in a later section can use an optional match_results object. If the algorithms return false, you are only allowed to call match_results::empty() or match_results::size(); anything else is undefined. When the algorithms return true, a match is found and you can inspect the match_results object for what exactly got matched. How to do this is explained with examples in the following sections.

## regex_match() Example

The function prototypes in the previous section might look complicated, but actually using regex_match() is not complicated at all.

Suppose you want to write a program that asks the user to enter a date in the following format year/month/day where year is four digits, month is a number between 1 and 12, and day is a number between 1 and 31. You can use a regular expression together with the regex_match() algorithm to validate the user input as follows. The details of the regular expression are explained after the code:

![](img/54b594caaf7430c479dc1b5dd490a4e6_563_0.png)

```
regex r("^\\d{4}/(?:0?[1-9]|1[0-2])/(?:0?[1-9]|[1-2][0-9]|3[0-1])$");
while (true) {
    cout << "Enter a date (year/month/day) (q=quit): ";
    string str;
    if (!(getline(cin, str) || str == "q"))
        break;
    if (regex_match(str, r))
        cout << " Valid date." << endl;
    else
        cout << " Invalid date!" << endl;
}
```

Code snippet from RegularExpressions\\regex_match_dates_1.cpp

The first slash creates the regular expression. The expression consists of three parts separated by a forward slash / character, one part for year, one for month, and one for day. The following list explains these parts:
