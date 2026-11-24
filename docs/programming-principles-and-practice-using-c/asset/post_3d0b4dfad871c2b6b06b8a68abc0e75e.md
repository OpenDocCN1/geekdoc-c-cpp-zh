
set of rules here. Furthermore, every good coding standard is designed for a particular application area and for a particular set of programmers. So, we don't make any pretenses of universality.

The rules are numbered and contain a (brief) rationale. Many rules contain examples for easier comprehension. We distinguish between recommendations, which a programmer may occasionally decide to ignore, and firm rules, which must be followed. In a real set of rules, a firm rule can usually be broken (only) with written permission from a supervisor. Each violation of a recommendation or a firm rule requires a comment in the code. Any exceptions to a rule can be listed in the rule. A firm rule is identified by a capital R in its number. A recommendation is identified by a lowercase r in its number.

## The rules are classified as

- General
- Preprocessor
- Naming and layout
- Class rules
- Function and expression rules
- Hard real-time
- Critical systems

The "hard real-time" and "critical systems" rules apply only to projects classified as such.

Compared to a good real-world coding standard, our terminology is underspecified (e.g., what does "critical" really mean?) and the rules overly terse. Similarities between these rules and the JSF++ rules (see §25.6.2) are not accidental; I helped formulate the JSF++ rules. However, the code examples in this book do not conform to the rules below – after all, the book code is not critical embedded systems code.

## General rules

### R100: Any one function or class shall contain no more than 200 logical source lines of code (non-comments).

Reason: Long functions and long classes tend to be complex and therefore difficult to comprehend and test.

### r101: Any one function or class should fit on a screen and serve a single logical purpose.

Reason: A programmer looking at only part of a function or class is more likely to overlook a problem. A function that tries to perform several logical functions is likely to be longer and more complex than one that doesn't.

### R102: All code shall conform to ISO/IEC 14882:2003(E) standard C++.

Reason: Language extensions or variations from ISO/IEC 14882 are likely to be less stable, to be less well specified, and to limit portability.

## Preprocessor rules

### R200: No macros shall be used except for source control using #ifdef and #ifndef.

Reason: Macros don't obey scope and type rules. Macro use is not obvious when visually examining source text.

### R201: #include shall be used only to include header (*.h) files.

Reason: #include is used to access interface declarations – not implementation details.

### R202: All #include directives shall precede all non-preprocessor declarations.

Reason: An #include in the middle of a file is more likely to be overlooked by a reader and to cause inconsistencies from a name resolved differently in different places.

### R203: Header files (*.h) shall not contain non-const variable definitions or non-inline non-template function definitions.

Reason: Header files should contain interface declarations – not implementation details. However, constants are often seen as part of the interface, some very simple functions need to be inline (and therefore in headers) for performance, and current template implementations require complete template definitions in headers.

## Naming and layout

### R300: Indentations shall be used and be consistent within the same source file.

Reason: Readability and style.

### R301: Each new statement starts on a new line.

Reason: Readability.

Example:
```
int a = 7; x = a+7; f(x,9); // violation
int a = 7; // OK
x = a+7; // OK
f(x,9); // OK
```

Example:
```
if (p<q) cout << *p; // violation
```

Example:
```
if (p<q)
    cout << *p; // OK
```

### R302: Identifiers should be given descriptive names.

Identifiers may contain common abbreviations and acronyms.
When used conventionally, x, y, i, j, etc. are descriptive.
Use the number_of_elements style rather than the numberOfElements style.
Hungarian notation shall not be used.
Type, template, and namespace names (only) start with a capital letter.
Avoid excessively long names.

Example: Device_driver and Buffer_pool.
Reason: Readability.
Note: Identifiers starting with an underscore are reserved to the language implementation by the C++ standard and thus banned.
Exception: When calling an approved library, the names from that library may be used.
Exception: Macro names used for #include guards.

### R303: Identifiers shall not differ only by

- A mixture of case
- The presence/absence of the underscore character
- The interchange of the letter O with the number 0 or the letter D
- The interchange of the letter l with the number 1 or the letter I
- The interchange of the letter S with the number 5
- The interchange of the letter Z with the number 2
- The interchange of the letter n with the letter h

Example: Head and head // violation
Reason: Readability.

### R304: No identifier shall be in all capital letters and underscores.

Example: BLUE and BLUE_CHEESE // violation
Reason: All capital letters are widely used for macros that may be used in #include files for approved libraries.

## Function and expression rules

### r400: Identifiers in an inner scope should not be identical to identifiers in an outer scope.

Example:
```
int var = 9; { int var = 7; ++var; } // violation: var hides var
```

Reason: Readability.

### R401: Declarations shall be declared in the smallest possible scope.

Reason: Keeping initialization and use close minimizes chances of confusion; letting a variable go out of scope releases its resources.

### R402: Variables shall be initialized.

Example:
```
int var; // violation: var is not initialized
```

Reason: Uninitialized variables are a common source of errors.

Exception: An array or a container that is immediately filled from input need not be initialized.

### R403: Casts shall not be used.

Reason: Casts are a common source of errors.

Exception: dynamic_cast may be used.

Exception: New-style casts may be used to convert hardware addresses into pointers and 'void' received from sources external to a program (e.g., a GUI library) into pointers of a proper type.

### R404: Built-in arrays shall not be used in interfaces; that is, a pointer as function argument shall be assumed to point to a single element. Use Array_ref to pass arrays.

Reason: An array is passed as a pointer and its number of elements is not carried along to the called function. Also, the combination of implicit array-to-pointer conversion and implicit derived-to-base conversion can lead to memory corruption

## Class rules

### R500: Use class for classes with no public data members. Use struct for classes with no private data members. Don't use classes with both public and private data members.

Reason: Clarity.

### r501: If a class has a destructor or a member of pointer or reference type, it must have a copy constructor and a copy assignment defined or prohibited.

Reason: A destructor usually releases a resource. The default copy semantics rarely does “the right thing” for pointer and reference members or for a class with a destructor.

### R502: If a class has a virtual function it must have a virtual destructor.

Reason: A class has a virtual function so that it can be used through a base class interface. A function that knows an object only through that base class may delete it and derived classes need a chance to clean up (in their destructors).

### r503: A constructor that accepts a single argument must be declared explicit.

Reason: To avoid surprising implicit conversions.

## Hard real-time rules

### R800: Exceptions shall not be used.

Reason: Not predictable.

### R801: new shall be used only during startup.

Reason: Not predictable.

Exception: placement-new (with the standard meaning) may be used for memory allocated from stacks.

### R802: delete shall not be used.

Reason: Not predictable; can cause fragmentation.

### R803: dynamic_cast shall not be used.

Reason: Not predictable (assuming common implementation technique).

### R804: The standard library containers, except `std::array`, shall not be used.

Reason: Not predictable (assuming common implementation technique).

## Critical systems rules

### R900: Increment and decrement operations shall not be used as sub-expressions.

Example:
```
int x = v[++i]; // violation
```

Example:
```
++i;
int x = v[i]; // OK
```

Reason: Such an increment might be overlooked.

### R901: Code should not depend on precedence rules below the level of arithmetic expressions.

Example:
```
x = a*b+c; // OK
```

Example:
```
if (a<b || c<=d) // violation: parenthesize (a<b) and (c<=d)
```
