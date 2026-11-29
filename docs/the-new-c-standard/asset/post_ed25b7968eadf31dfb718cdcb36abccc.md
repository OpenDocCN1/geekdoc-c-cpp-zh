
Use of extensions is not in itself poor practice; it depends on why the extension is being used. An extension providing functionality that is not available through any other convenient means can be very attractive. Use of a construct, an extension or otherwise, after considering all other possibilities is good engineering practice.

A commonly experienced problem with vendor extensions is that they are not fully specified in the associated documentation. Every construct in the C Standard has been looked at by many vendors and its consequences can be claimed to have been very well thought through. The same can rarely be said to apply to a vendor’s extensions. In many cases the only way to find out how an extension behaves, in a given situation, is to write test cases.

Some extensions interact with constructs already defined in the C Standard. For instance, some implementations[22] define a type, using the identifier *bit* to indicate a 1-bit representation, or using the punctuation ^ as a binary operator that extracts the value of a bit from its left operand (whose position is indicated by the right operand).[1728] This can be a source of confusion for readers of the source code who have usually not been trained to expect this usage.

Experience shows that a common problem with the use of extensions is that it is not possible to quantify the amount of usage in source code. If use is made of extensions, providing some form of documentation for the usage can be a useful aid in estimating the cost of future ports to new platforms.

The cost/benefit of any extensions that are used shall be evaluated and documented.

- their use has been isolated within a small number of functions, or translation units,
- all functions containing an occurrence of an extension contain a comment at the head of the function definition listing the extensions used,
- test cases have to be written to verify that the extension operates as specified in the vendor’s documentation. Test cases shall also be written to verify that use of the extension outside of the context in which it is defined is flagged by the implementation.

Some of the functions in the C library have the same name as functions defined by POSIX. POSIX, being an API-based standard (essentially a complete operating system) vendors have shown more interest in implementing the POSIX functionality.

## Example

The following is an example of an extension, provided the `VENDOR_X` implementation is being used and the call to `f` is followed by a call to a trigonometric function, that affects the behavior of a strictly conforming program.

```c
1 #include <math.h>
2
3 #if defined(VENDOR_X)
4 #include "vmath.h"
5 #endif
6
7 void f(void)
8 {
9 /*
10 * The following function call causes all subsequent calls
11 * to functions defined in <math.h> to treat their argument
12 * values as denoting degrees, not radians.
13 */
14 switch_trig_to_degrees();
15 }
```

The following examples are pure extensions. Where might the coding guideline comments be placed?

```c
 1
 2  /* This function contains assembler.
 3  */
 4  void f(void)
 5  /* This function contains assembler.
 6  */
 7  {
 8
 9  /* This function contains assembler.
10  */
11  asm("make the coffee"); /* How do we know this is an extension? */
12  } /* At least we can agree this is the end of the function. */
13
14  void no_special_comment(void)
15  {
16  asm("open the biscuits");
17  }
18
19
20  void what_syntax_error(void)
21  {
22  asm wash up, afterwards
23  }
24
25  void not_isolated(void)
26  {
27  /*
28  Enough standard C code to mean the following is not isolated.
29  */
30  asm wait for, lunch
31  }
```

Footnote

2) A strictly conforming program can use conditional features (such as those in annex F) provided the use is guarded by a #ifdef directive with the appropriate macro.

## Commentary

The definition of a macro, or lack of one, can be used to indicate the availability of certain functionality. The #ifdef directive providing a natural, language, based mechanism for checking whether an implementation supports a particular optional construct. The POSIX standard[667] calls macros, used to check for the availability (i.e., an implementations’ support) of an optional construct, feature test macros.

### feature test macro

### C90

The C90 Standard did not contain any conditional constructs.

### C++

The C++ Standard also contains optional constructs. However, testing for the availability of any optional constructs involves checking the values of certain class members. For instance, an implementation’s support for the IEC 60559 Standard is indicated by the value of the member is_iec559 (18.2.1.2).

### IEC 60559

## Other Languages

There is a philosophy of language standardization that says there should only be one language defined by a standard (i.e., no optional constructs). The Pascal and C90 Standard committees took this approach. Other language committees explicitly specify a multilevel standard; for instance, Cobol and SQL both define three levels of conformance.

C (and C++) are the only commonly used languages that contain a preprocessor, so this type of optional construct-handling functionality is not available in most other languages.

## Common implementations

If an implementation does not support an optional construct appearing in source code, a translator often fails to translate it. This failure invariably occurs because identifiers are not defined. In the case of optional functions, which a translator running in a C90 mode to support implicit function declarations may not diagnose, there will be a link-time failure.

### Coding Guidelines

Use of a feature test macro highlights the fact that support for a construct is optional. The extent to which this information is likely to be already known to the reader of the source will depend on the extent to which a program makes use of the optional constructs. For instance, repeated tests of the __STDC_IEC_559__ macro in the source code of a program that extensively manipulates IEC 60559 format floating-point values complicates the visible source and conveys little information. However, testing this macro in a small number of places in the source of a program that has a few dependencies on the IEC 60559 format is likely to provide useful information to readers.

Use of a feature test macro does not guarantee that a program correctly performs the intended operations; it simply provides a visual reminder of the status of a construct. Whether an **#else** arm should always be provided (either to handle the case when the construct is not available, or to cause a diagnostic to be generated during translation) is a program design issue.

### Example

```c
    #include <fenv.h>

    void f(void)
    {
        #ifdef __STDC_IEC_559__
            fesetround(FE_UPWARD);
        #endif /* The case of macro not being defined is ignored. */

        #ifdef __STDC_IEC_559__
            fesetround(FE_UPWARD);
        #else
            #error Support for IEC 60559 is required
        #endif

        #ifdef __STDC_IEC_559__
            fesetround(FE_UPWARD);
        #else
            /*
             * An else arm that does nothing.
             * Does this count as handling the alternative?
             */
        #endif
    }
```

97 For example:

```c
    #ifdef __STDC_IEC_559__  /* FE_UPWARD defined */
        /* ... */
        fesetround(FE_UPWARD);
        /* ... */
    #endif
```

3) This implies that a conforming implementation reserves no identifiers other than those explicitly reserved in this International Standard.

## Commentary

If an implementation did reserve such an identifier, then its declaration could clash with one appearing in a strictly conforming program (probably leading to a diagnostic message being generated). The issue of reserved identifiers is discussed in more detail in the library section.

### C++

The clauses 17.4.3.1, 17.4.4, and their associated subclauses list identifier spellings that are reserved, but do not specify that a conforming C++ implementation must not reserve identifiers having other spellings.

## Common Implementations

In practice most implementation’s system headers do define (and therefore could be said to reserve) identifiers whose spelling is not explicitly reserved for implementation use (see *Table 1897.1*). Many implementations that define additional keywords are careful to use the double underscore, __, prefix on their spelling. Such an identifier spelling is not always seen as being as readable as one without the double underscore. A commonly adopted renaming technique is to use a predefined macro name that maps to the double underscore name. The developer can always **#undef** this macro if its name clashes with identifiers declared in the source.

It is very common for an implementation to predefine several macros. These macros are either defined within the program image of the translator, or come into existence whenever one of the standard-defined headers is included. The names of the macros usually denote properties of the implementation, such as SYSTEME_BSD, WIN32, unix, hp9000s800, and so on.

Identifiers defined by an implementation are visible via headers, which need to be included, and via libraries linked in during the final phase of translation. Most linkers have an *only extract the symbols needed* mode of working, which enables the same identifier name to be externally visible in the developers’ translation unit and an implementation’s library. The developers’ translation unit is linked first, resolving any references to its symbol before the implementation’s library is linked.

## Coding Guidelines

Coding guidelines cannot mandate what vendors (translator, third-party library, or systems integrator) put in the system headers they distribute. Coding guideline documents need to accept the fact that almost no commercial implementations meet this requirement.

Requiring that all identifiers declared in a program first be **#undef** ed, on the basis that they may also be declared in a system header, would be overkill (and would only remove previously defined macro names). Most developers use a suck-it-and-see approach, changing the names of any identifiers that do clash.

Identifier name clashes between included header contents and developer written file scope declarations are likely to result in a diagnostic being issued during translation. Name usage clashes between header contents and block scope identifier definitions may sometimes result in a diagnostic; for instance, the macro replacement of an identifier in a block scope definition resulting in a syntax or constraint violation.

Measurements of code show (see *Table 98.1*) that most existing code often contains many declarations of identifiers whose spellings are reserved for use by implementations. Vendors are aware of this usage and often link against the translated output of developer written code before finally linking against implementation libraries (on the basis that resolving name clashes in favour of developer defined identifiers is more likely to produce the intended behavior).

Whether the cost of removing so many identifier spellings potentially having informative semantics, to readers of the source, associated with them is less than the benefit of avoiding possible name clash problems with implementation provided libraries is not known. No guideline recommendation is given here.
