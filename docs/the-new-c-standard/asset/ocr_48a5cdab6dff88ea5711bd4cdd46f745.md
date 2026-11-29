point to the same function, they compare equal. If two pointers to function types compare equal, either both are null pointers, or both point to the same function.

The admission that a pointer one past the end of an object and a pointer to the start of a different object compare equal, if the implementation places the latter immediately following the former in the address space, is new in C99 (but it does describe the behavior of most C90 implementations).

# C++

> Two pointers of the same type compare equal if and only if they are both null, both point to the same object or function, or both point one past the end of the same array.

This specification does not include the cases:

+   - “(including a pointer to an object and a subobject at its beginning)”, which might be deduced from wording given elsewhere,
+   - “or one is a pointer to one past the end of one array object and the other is a pointer to the start of a different array object that happens to immediately follow the first array object in the address space”.

The C++ Standard does not prevent an implementation from returning a result of true for the second case, but it does not require it. However, the response to C++ DR #073 deals with the possibility of a pointer pointing not past the end of an object comparing equal, in some implementations, to the address of another object. Wording changes are proposed that acknowledge this possibility.

# Other Languages

These requirements usually hold for implementations of other languages, but are rarely expressed explicitly.

# Common Implementations

If two pointers point to the same object, and the lifetime of that object ends, most implementations will continue to compare those pointers as being equal, even though they no longer point at an object. If an integer value is cast to a pointer type and assigned to two pointers, most implementations will compare those pointers as equal, even though neither of them may be the null pointer constant or have ever pointed at an object.

# 6.5.10 Bitwise AND operator

```
AND-expression:
 equality-expression
 AND-expression & equality-expression
```

# Commentary

> From decvax!harpo!npoiv!alice!research!dmr Fri Oct 22 01:04:10 1982 Subject: Operator precedence Newsgroups: net.lang.c
> 
> The priorities of && & | vs. == etc. came about in the following way.
> 
> Early C had no separate operators for & && or | and ||. (Got that?) Instead it used the notion (inherited from B and BCPL) of “truth-value context”: where a Boolean value was expected, after “if” and “while” and so forth, the & and | operators were interpreted as & and || are now; in ordinary contexts, the bitwise interpretations were used. It worked out pretty well, but was hard to explain. (There was the notion of “top-level operators” in a truth-value context.)
> 
> The precedence of & and | were as they are now.