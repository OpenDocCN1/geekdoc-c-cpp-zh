```
If I input
EUR 1234,567
or just
1234,567
the output would be
1.234,56 €
```

# ## 16.4.3 Time and Date Formatting

The two facets time_get<> and time_put<> in the category time provide services for parsing and formatting of times and dates. This is done by the member functions that operate on objects of type tm. This type is defined in the header file <ctime>. The objects are not passed directly; rather, a pointer to them is used as the argument.

Both facets in the time category depend heavily on the behavior of the function strftime(), also defined in the header file <ctime>. This function uses a string with conversion specifiers to produce a string from a tm object. Table 16.17 provides a brief summary of the conversion specifiers. The same conversion specifiers are also used by the time_put facet.

Of course, the exact string produced by strftime() depends on the C locale in effect. The examples in the table are given for the "C" locale.

# ### Time and Date Formatting

The time_put<> facet is used for formatting times and dates. It is a class template that takes as arguments a character type charT and an optional output iterator type OutIt. The latter defaults to type ostreambuf_iterator (see Section 15.13.2, page 828).

The time_put<> facet defines two functions called put(), which are used to convert the date information stored in an object of type tm into a sequence of characters written to an output iterator. Table 16.18 lists the members of the facet time_put<.

As you can see, all put() members of the time_put facet use the following first four arguments:

+   - to is the output iterator to which the time is written. put() returns a copy of this iterator with the position immediately after the last character written. Here, you can also pass a stream, which will be converted into a stream iterator.
+   - fmt is a stream object of type std::ios_base that defines the formatting. It is usually a stream, imbued by the required locale and facets.
+   - fill is a character to use in case a filling character is needed.
+   - val is the time value of type tm storing the date to be formatted.

The first form of put() uses cvt to pass one of the conversion specifiers to strftime(), listed in Table 16.17, to define the requested formatting.

The second form of put() allows you to provide an optional modifier. The meaning of the argument mod is not defined by the standard. It is intended to be used as a modifier to the conversion as found in several implementations of the strftime() function.