# 15.3.3 Regular Expressions

If you’re starting to develop the security mindset, the PHP code in Example 15.11 should have concerned you. Although we are excluding some invalid values, others could get through. For example, though our code forces the state code to be two characters in length, it would not prevent invalid codes such as “XX” or “ ” (two spaces) from getting through. Similarly, our ZIP code checking would allow any five-character string such as “hello” as a ZIP code. This section introduces a powerful technique to address this issue.

What we’d really like is to use expression patterns of characters in a more abstract way. It would be nice if the code were closer to the way we speak about text, such as to say, “I want to allow only 5-digit integers for this field.” Luckily there is a feature present in PHP, JavaScript, and many other programming languages built just for this purpose: regular expressions.

> **regular expression**
> A concise representation of a pattern of text characters. Useful for matching, search / replace, and validation.

A regular expression (“regex”) is an encoded representation of a pattern of text characters. You can write a regular expression that describes 5-digit integers, or email addresses, or words that end with “ing”, or almost any pattern you can imagine. Many programming languages have the ability to apply a regular expression to a string of text, either to see whether the string fits the pattern described by the regular expression, or to search/replace that pattern within the string with some other text. Some software programs such as text editors also support regular expressions, such as in the Find and Replace feature.

Regular expressions are not really a web security feature. They have many other uses outside of this topic area for dealing with various text input data. But their usage is very helpful when validating input data and helping to keep sites safe from various attacks, so they are presented in detail here.

# Regular Expression Syntax

A regular expression typically begins and ends with / slash characters. Between the slashes, you write the sequence of characters to match. In general, if you simply write several characters in a row, the expression will try to match those characters. For example, the regular expression /abc/ looks for strings that contain the text “abc” within them. Note that regular expressions by default look for substrings: /abc/ matches “abc” but also “helloabcgoodbye” or “abbc d” or “!§$abc**”. It would not, however, match strings like “fedcba”, “ab c”, “ABC”, or “hi”. The characters (by default) must appear in the same capitalization and in the same order, consecutively. If you want the regex to ignore case, you can write an i character after the closing / slash; for example, /abc/i would match any string that contained a substring such as “abc”, “ABC”, “abc”, “Abc”, and so on.

Some characters have special meaning within a regular expression. For example, the dot . character is a wildcard that matches any single character. The regular expression /M. Bell/ would match strings such as “Ma Bell”, “Mr Belly”, “MS Bellevue”, or “ADAM! Bell”.

There are other special characters that apply logic within the regex. The | pipe character means “or”, and it indicates that any one of a group of choices should be matched. The regex /abc|def|g/ looks for any string that contains “abc”, or “def”, or “g” as a substring. (There is no & “and” opera tor because it is implicit; if you write several characters in a row, all of them must be matched.)

Parentheses, ( ), are used for grouping. For example, /(Homer|Marge|Bart) Simpson/ would match any string that contains “Homer Simpson”, “Marge Simpson”, or “Bart Simpson” as a substring. (Without parentheses, the same regex would look for any string that contains “Homer”, or “Marge”, or “Bart Simpson”. That is, it would not look for “ Simpson” except for after “Bart”.)

As in other contexts, the backslash \ is used as an escape character in regular expressions. If you literally want to match a dot, or a left parenthesis (or many other special characters such as / \ $. [ { ( ) ] ^ * + + or ?), you can precede that character in the regex by \. For example, the regular expres sion /\<br \/>/ matches a string containing “<br />” as a substring.