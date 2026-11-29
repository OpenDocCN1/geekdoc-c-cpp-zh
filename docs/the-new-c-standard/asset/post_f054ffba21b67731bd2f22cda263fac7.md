
| Code Point Range | UTF-8 Byte Sequence |
| --- | --- |
| U+00000000–U+0000007F | 0xxxxxxx |
| U+00000080–U+000007FF | 110xxxxx 10xxxxxx |
| U+00000800–U+0000FFFF | 1110xxxx 10xxxxxx 10xxxxxx |
| U+00010000–U+001FFFFF | 11110xxx 10xxxxxx 10xxxxxx 10xxxxxx |
| U+00200000–U+03FFFFFF | 111110xx 10xxxxxx 10xxxxxx 10xxxxxx 10xxxxxx |
| U+04000000–U+7FFFFFFF | 1111110x 10xxxxxx 10xxxxxx 10xxxxxx 10xxxxxx 10xxxxxx |

### C++

> > ISO/IEC 10646-1:1993 *Information technology – Universal Multiple-Octet Coded Character Set (UCS) – Part 1: Architecture and Basic Multilingual Plane*
> >
> > 1.2p1

ISO/IEC 10646:2003 is not divided into parts and the C++ Standard encourages the possibility of applying the most recent editions of standards.

Dated references

29 IEC 60559:1989, *Binary floating-point arithmetic for microprocessor systems* (previously designated IEC 559:1989). IEC 60559

### Commentary

The term *IEEE floating point* is often heard. This usage came about because the original standards on this topic were published by the IEEE. This standard for binary floating-point arithmetic is what many host processors have been providing for over a decade. However, its use is not mandated by C99. See annex E 1 for a discussion of the relationship between this standard and other related floating-point standards from which it was derived.

### C90

This standard did not specify a particular floating-point format, although the values given as an example for `<float.h>` were IEEE-754 specific (which is now an International Standard, IEC 60559).

### C++

There is no mention of this document in the C++ Standard.

### Common Implementations

Figueroa del Cid[431] provides an extensive discussion on what the phrase *support the IEEE floating-point standard* might be interpreted to mean.

The representation for binary floating-point specified in this standard is used by the Intel x86 processor family, Sun SPARC, HP PA-RISC, IBM PowerPC, HP—was DEC—Alpha, and the majority of modern processors (some DSP processors support a subset, or make small changes, for cost/performance reasons; while others have more substantial differences e.g., TMS320C3x[1371] uses two’s complement). There is also a publicly available software implementation of this standard.[562]

Other representations are still supported by processors (IBM 390 and HP—was DEC—VAX) having an existing customer base that predates the publication the documents on which this standard is based. These representations will probably continue to be supported for some time because of the existing code that relies on it (the IBM 390 and HP—was DEC—Alpha support both their companies respective older representations and the IEC 60559 requirements).

### Coding Guidelines

There is a common belief that once the IEC 60559 Standard has been specified all of its required functionality will be provided by conforming implementations. It is possible that a C program’s dependencies on IEC 60559 constructs, which can vary between implementations, will not be documented because of this common, incorrect belief (the person writing documentation is not always the person who is familiar with this standard).

Like the C Standard the IEC 60559 Standard does not fully specify the behavior of every construct.[711] It also provides optional behavior for some constructs, such as when underflow is raised, and has optional constructs that an implementation may or may not make use of, such as double standard. C99 does not always provide a method for finding out an implementation’s behavior in these optional areas. For instance, there are no standard macros describing the various options for handling underflow.

## 3. Terms, definitions, and symbols

### C90

The title used in the C90 Standard was “Definitions and conventions”.

For the purposes of this International Standard, the following definitions apply.

### Commentary

These definitions override any that may appear in other standards documents (including ISO 2382). In some cases terms used in the standard have a meaning that is different from their *plain* English usage. For instance, in:

```
    int x_1,
        x_2;

    void f(void)
    {
        int x_1;
    }
```

the objects x_1 and x_2, at file scope, are said to have the same scope. However, there is a region of the program text in which one of these identifiers, x_1, is not visible (because of a declaration of the same name in a nested block).

### C++

> > *For the purposes of this International Standard, the definitions given in ISO/IEC 2382 and the following definitions apply.*

> > *The following subclauses describe the definitions (17.1), and method of description (17.3) for the library. Clause 17.4 and clauses 18 through 27 specify the contents of the library, and library requirements and constraints on both well-formed C++ programs and conforming implementations.*

### Coding Guidelines

Some writers of coding guidelines find the definition of terms used in the C Standard hard to understand, or at least think that their readers might. This belief then becomes the rationale for creating a *less-experienced, reader friendly* definition of terms. Your author knows of no published, or unpublished, survey of the ease, or difficulty, developers have with various technical terms. Having two sets of definitions of terms is likely to lead to confusion. There is no evidence that one set of terms is better, or worse, than any other.

The definition of terms, as defined in the C Standard and standards referenced by it, shall be used in coding guideline documents.

31 Other terms are defined where they appear in *italic type* or on the left side of a syntax rule.

### Commentary

In most cases the first use of a term is also where it is defined and hence where it usually appears in italic type.

### C90

The fact that terms are defined when they appear “on the left side of a syntax rule” was not explicitly specified in the C90 Standard.

### Coding Guidelines

A coding guidelines document cannot assume that its readers will start at the front and read each rule in turn. There are obvious advantages to collecting all terms, with a meaning specific to the guidelines, in an index or collecting them together in an annex. This is a usability issue that is outside the scope of these guidelines.

32 Terms explicitly defined in this International Standard are not to be presumed to refer implicitly to similar terms defined elsewhere.

### Commentary

The C Standard is absolving itself of any similar terms that may be defined in any other standard.

### Coding Guidelines

A coding guideline shall state that the terms defined by the C Standard are the ones that apply to itself.

33 Terms not defined in this International Standard are to be interpreted according to ISO/IEC 2382−1.

### Commentary

Terms defined in the C Standard take precedence. If the term is not defined there, refer to ISO/IEC 2382−1 (Part II of ISO/IEC 2382 deals with mathematical and logical operations and is also a useful source of definitions). There has been discussion within the Committee on terms that are not defined by either document, but are technical in nature. In these cases the common dictionary usage has been claimed to be applicable. The ISO Directives specify that the two dictionaries *The Shorter Oxford English Dictionary* and *The Concise Oxford Dictionary*, provide the definitions of nontechnical words.

> ISO 2382

### C++

> > *For the purposes of this International Standard, the definitions given in ISO/IEC 2382 and the following definitions apply.*

1.3p1

The C++ Standard thus references all parts of the above standard. Not just the first part.

### Coding Guidelines

While the above might appear to be a good sentence to include in a coding guidelines document, most developers are unlikely to have easy access to a copy of ISO/IEC 2382−1.

**Rev 33.1** All technical terms used in a coding guidelines document shall be defined in that document.

34 Mathematical symbols not defined in this International Standard are to be interpreted according to ISO 31-11.
