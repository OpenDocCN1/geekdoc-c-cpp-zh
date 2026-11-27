# # 1 General

# ## 1.1 Scope

1 This International Standard specifies requirements for implementations of the C++ programming language. The first such requirement is that they implement the language, so this International Standard also defines C++. Other requirements and relaxations of the first requirement appear at various places within this International Standard.

2 C++ is a general purpose programming language based on the C programming language as described in ISO/IEC 9899:2011 Programming languages — C (hereinafter referred to as the C standard). In addition to the facilities provided by C, C++ provides additional data types, classes, templates, exceptions, namespaces, operator overloading, function name overloading, references, free store management operators, and additional library facilities.

# ## 1.2 Normative references

1 The following referenced documents are indispensable for the application of this document. For dated references, only the edition cited applies. For undated references, the latest edition of the referenced document (including any amendments) applies.

+   (1.1) — Ecma International, ECMAScript Language Specification, Standard Ecma-262, third edition, 1999.
+   (1.2) — ISO/IEC 2382 (all parts), Information technology — Vocabulary
+   (1.3) — ISO/IEC 9899:2011, Programming languages — C
+   (1.4) — ISO/IEC 9899:2011/Cor.1:2012(E), Programming languages — C, Technical Corrigendum 1
+   (1.5) — ISO/IEC 9945:2003, Information Technology — Portable Operating System Interface (POSIX)
+   (1.6) — ISO/IEC 10646-1:1993, Information technology — Universal Multiple-Octet Coded Character Set (UCS) — Part 1: Architecture and Basic Multilingual Plane
+   (1.7) — ISO 80000-2:2009, Quantities and units — Part 2: Mathematical signs and symbols to be used in the natural sciences and technology

2 The library described in Clause 7 of ISO/IEC 9899:2011 is hereinafter called the C standard library.1
3 The operating system interface described in ISO/IEC 9945:2003 is hereinafter called POSIX.
4 The ECMAScript Language Specification described in Standard Ecma-262 is hereinafter called ECMA-262.

# ## 1.3 Terms and definitions

1 For the purposes of this document, the terms and definitions given in ISO/IEC 2382-1:1993 and the terms, definitions, and symbols given in ISO 80000-2:2009 apply, as do the following definitions.

2 17.3 defines additional terms that are used only in Clauses 17 through 30 and Annex D.

3 Terms that are used only in a small portion of this International Standard are defined where they are used and italicized where they are defined.

# ### 1.3.1 access

(execution-time action) to read or modify the value of an object

1) With the qualifications noted in Clauses 18 through 30 and in C.5, the C standard library is a subset of the C++ standard library.