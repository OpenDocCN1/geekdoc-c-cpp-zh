Manipulating the behavior of these functions for specific locales is done with a corresponding table of masks that is passed as a constructor argument:

```
```cpp
// create and initialize the table
std::ctype_base::mask mytable[std::ctype<char>::table_size] = {
}; ...
```
```

```
```cpp
// use the table for the ctype<char> facet ct
std::ctype<char> ct(mytable, false);
```
```

This code constructs a ctype<char> facet that uses the table mytable to determine the character class of a character. More precisely, the character class of the character c is determined by
mytable[static_cast<unsigned char>(c)]

The static member table_size is a constant defined by the library implementation and gives the size of the lookup table. This size is at least 256 characters. The second optional argument to the constructor of ctype<char> indicates whether the table should be deleted if the facet is destroyed. If it is true, the table passed to the constructor is released by using delete[] when the facet is no longer needed.

The member function table() is a protected member function that returns the table that is passed as first argument to the constructor. The static protected member function classic_table() returns the table that is used for character classification in the classic C locale.

# ## Global Convenience Functions for Character Classification

Convenient use of the ctype<> facets is provided by predefined global functions. Table 16.25 lists all the global functions. Note that for regular expressions, the same character classifications are possible (see Section 14.8, page 738).

For example, the following expression determines whether the character c is a lowercase letter in the locale loc:
std::islower(c,loc)

It returns a corresponding value of type bool.

The following expression returns the character c converted into an uppercase letter if c is a lowercase letter in the locale loc:
std::toupper(c,loc)

If c is not a lowercase letter, the first argument is returned unmodified.

The expression
std::islower(c,loc)

is equivalent to the following expression:
std::use_facet<std::ctype<char>>(loc).is(std::ctype_base::lower,c)

This expression calls the member function is() of the facet ctype<char>. is() determines whether the character c fulfills any of the character properties that are passed as the bitmask in the