> > Prefer the standard to the offbeat.
> > – Strunk & White

+   - Introduction
+   - Character Classification
+     - Classification Functions; Character Traits
+   - Strings
+     - `string` vs. C-Style Strings; Constructors; Fundamental Operations; String I/O; Numeric Conversions; STL-like Operations; The `find` Family; Substrings
+   - Advice

# 36.1 Introduction

The standard library offers character classification operations in `cctype` (§36.2), strings with associated operations in `string` (§36.3), regular expression matching in `regex` (Chapter 37), and support for C-style strings in `cstring` (§43.4). Handling of different character sets, encodings, and conventions (`locales`) is discussed in Chapter 39.

A simplified `string` implementation is presented in §19.3.

# 36.2 Character Classification

The standard library provides classification functions to help users to manipulate strings (and other character sequences) and traits specifying properties of a character type to help implementers of operations on strings.