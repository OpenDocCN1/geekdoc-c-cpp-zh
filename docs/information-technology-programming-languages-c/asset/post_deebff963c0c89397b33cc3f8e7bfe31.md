
## 30.10.8.1 Generic pathname format [fs.path.generic]

pathname:
    root-name_opt root-directory_opt relative-path
root-name:
    operating system dependent sequences of characters
    implementation-defined sequences of characters
root-directory:
    directory-separator
relative-path:
    filename
    filename directory-separator relative-path
    an empty path
filename:
    non-empty sequence of characters other than directory-separator characters
directory-separator:
    preferred-separator directory-separator_opt
    fallback-separator directory-separator_opt
preferred-separator:
    operating system dependent directory separator character
fallback-separator:
    /, if preferred-separator is not /

1 [Note: Operating systems often place restrictions on the characters that may be used in a filename. For wide portability, users may wish to limit filename characters to the POSIX Portable Filename Character Set:
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
a b c d e f g h i j k l m n o p q r s t u v w x y z
0 1 2 3 4 5 6 7 8 9 . _ - — end note]

2 Except in a root-name, multiple successive directory-separator characters are considered to be the same as one directory-separator character.

3 The filename dot (30.10.4) is treated as a reference to the current directory. The filename dot-dot (30.10.4) is treated as a reference to the parent directory. What the filename dot-dot refers to relative to root-directory is implementation-defined. Specific filenames may have special meanings for a particular operating system.

4 A root-name identifies the starting location for pathname resolution (30.10.4). If there are no operating system dependent root-names, at least one implementation-defined root-name is required. [Note: Many operating systems define a name beginning with two directory-separator characters as a root-name that identifies network or other resource locations. Some operating systems define a single letter followed by a colon as a drive specifier — a root-name identifying a specific device such as a disk drive. — end note]

5 If a root-name is otherwise ambiguous, the possibility with the longest sequence of characters is chosen. [Note: On a POSIX-like operating system, it is impossible to have a root-name and a relative-path without an intervening root-directory element. — end note]

## 30.10.8.2 path conversions [fs.path.cvt]

### 30.10.8.2.1 path argument format conversions [fs.path.fmt.cvt]

1 [Note: The format conversions described in this section are not applied on POSIX-based operating systems because on these systems:

- (1.1) — The generic format is acceptable as a native path.

- (1.2) — There is no need to distinguish between native format and generic format in function arguments.

- (1.3) — Paths for regular files and paths for directories share the same syntax.
— end note]

2 Several functions are defined to accept detected-format arguments, which are character sequences. A detected-format argument represents a path using either a pathname in the generic format (30.10.8.1) or a pathname in the native format (30.10.4). Such an argument is taken to be in the generic format if and only if it matches the generic format and is not acceptable to the operating system as a native path.

3 [Note: Some operating systems may have no unambiguous way to distinguish between native format and generic format arguments. This is by design as it simplifies use for operating systems that do not require disambiguation. An implementation for an operating system where disambiguation is required is permitted to distinguish between the formats. — end note]

4 Pathnames are converted as needed between the generic and native formats in an operating-system-dependent manner. Let G(n) and N(g) in a mathematical sense be the implementation's functions that convert native-to-generic and generic-to-native formats respectively. If g=G(n) for some n, then G(N(g))=g; if n=N(g) for some g, then N(G(n))=n. [Note: Neither G nor N need be invertible. — end note]

5 If the native format requires paths for regular files to be formatted differently from paths for directories, the path shall be treated as a directory if its last element is a directory-separator; otherwise it shall be treated as a path to a regular file.

6 [Note: A path stores a native format pathname (30.10.8.4.6) and acts as if it also stores a generic format pathname, related as given below. The implementation may generate the generic format pathname based on the native format pathname (and possibly other information) when requested. — end note]

7 When a path is constructed from or is assigned a single representation separate from any path, the other representation is selected by the appropriate conversion function (G or N).

8 When the (new) value p of one representation of a path is derived from the representation of that or another path, a value q is chosen for the other representation. The value q converts to p (by G or N as appropriate) if any such value does so; q is otherwise unspecified. [Note: If q is the result of converting any path at all, it is the result of converting p. — end note]

### 30.10.8.2.2 path type and encoding conversions

```
[fs.path.type.cvt]
```

1 For member arguments that take character sequences representing paths and for member functions returning strings, value type and encoding conversion is performed if the value type of the argument or return value differs from path::value_type. For the argument or return value, the method of conversion and the encoding to be converted to is determined by its value type:

- (1.1) — char: The encoding is the native narrow encoding (30.10.4). The method of conversion, if any, is operating system dependent. [Note: For POSIX-based operating systems path::value_type is char so no conversion from char value type arguments or to char value type return values is performed. For Windows-based operating systems, the native narrow encoding is determined by calling a Windows API function. — end note] [Note: This results in behavior identical to other C and C++ standard library functions that perform file operations using narrow character strings to identify paths. Changing this behavior would be surprising and error prone. — end note]

- (1.2) — wchar_t: The encoding is the native wide encoding (30.10.4). The method of conversion is unspecified. [Note: For Windows-based operating systems path::value_type is wchar_t so no conversion from wchar_t value type arguments or to wchar_t value type return values are performed. — end note]

- (1.3) — char16_t: The encoding is UTF-16. The method of conversion is unspecified.

- (1.4) — char32_t: The encoding is UTF-32. The method of conversion is unspecified.

2 If the encoding being converted to has no representation for source characters, the resulting converted characters, if any, are unspecified. Implementations should not modify member function arguments if already of type path::value_type.

## 30.10.8.3 path requirements [fs.path.req]

1 In addition to the requirements (30.10.5), function template parameters named Source shall be one of:

- (1.1) — basic_string<EcharT, traits, Allocator>. A function argument const Source& source shall have an effective range [source.begin(), source.end()).

- (1.2) — basic_string_view<EcharT, traits>. A function argument const Source& source shall have an effective range [source.begin(), source.end()).

- (1.3) — A type meeting the input iterator requirements that iterates over a NTCTS. The value type shall be an encoded character type. A function argument const Source& source shall have an effective range [source, end) where end is the first argument value with an element value equal to iterator_traits<Source>::value_type().

- (1.4) — A character array that after array-to-pointer decay results in a pointer to the start of a NTCTS. The value type shall be an encoded character type. A function argument const Source& source shall have an effective range [source, end) where end is the first argument value with an element value equal to iterator_traits<decay_t<Source>>::value_type().

2 Functions taking template parameters named Source shall not participate in overload resolution unless either

- (2.1) — Source is a specialization of basic_string or basic_string_view, or

- (2.2) — the qualified-id iterator_traits<decay_t<Source>>::value_type is valid and denotes a possibly const encoded character type (17.8.2).

3 [Note: See path conversions (30.10.8.2) for how the value types above and their encodings convert to path::value_type and its encoding. — end note]

4 Arguments of type Source shall not be null pointers.

## 30.10.8.4 path members [fs.path.member]

### 30.10.8.4.1 path constructors [fs.path.construct]

```
path() noexcept;
```

- 1 Effects: Constructs an object of class path.

- 2 Postconditions: empty() == true.

```
path(const path& p);
```

```
path(path&& p) noexcept;
```

- 3 Effects: Constructs an object of class path having the same pathname in the native and generic formats, respectively, as the original value of p. In the second form p is left in a valid but unspecified state.

```
path(string_type&& source, format fmt = auto_format);
```

- 4 Effects: Constructs an object of class path for which the pathname in the detected-format of source has the original value of source (30.10.8.2.1), converting format if required (30.10.8.2.1). source is left in a valid but unspecified state.

```
template<class Source> path(const Source& source, format fmt = auto_format);
```

```
template<class InputIterator> path(InputIterator first, InputIterator last, format fmt = auto_format);
```

- 5 Effects: Let s be the effective range of source (30.10.8.3) or the range [first, last), with the encoding converted if required (30.10.8.2). Finds the detected-format of s (30.10.8.2.1) and constructs an object of class path for which the pathname in that format is s.
