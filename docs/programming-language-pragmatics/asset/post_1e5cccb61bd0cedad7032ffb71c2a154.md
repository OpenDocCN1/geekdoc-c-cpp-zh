
arguably the most aggressive integration of functional features into an imperative language. Has first-class and higher order functions, local type inference, lazy evaluation, pattern matching, currying, tail recursion, rich generics (with covariance and contravariance), message-based concurrency, trait-based inheritance (sort of a cross between classes and interfaces). Heavily used in both industry and academia. Development funded by the European Research Council. On-line resources at scala-lang.org/.

**Scheme:** A small, elegant dialect of Lisp (see also Lisp) developed in the mid-1970s by Guy Steele and Gerald Sussman. Has static scoping and true first-class functions. Widely used for teaching. The sixth revised standard (R6RS) [SDF+07], released in 2007, substantially increased the size of the language; in the wake of subsequent objections, the R7RS standard [SCG+13] codifies a small core language similar to the R5RS version and a larger set of extensions. Earlier version standardized by the IEEE and ANSI [Ins91]. The book by Abelson and Sussman [AS96], long used for introductory programming classes at MIT and elsewhere, is a classic guide to fundamental programming concepts, and to functional programming in particular. On-line resources at community.schemewiki.org/.

**Simula:** Designed at the Norwegian Computing Center, Oslo, in the mid-1960s by Ole-Johan Dahl, Bjørn Myhrhaug, and Kristen Nygaard [BDMN73, ND78]. Extends Algol 60 with classes and coroutines. The name of the language reflects its suitability for discrete-event simulation (Section C-9.5.4). Free Simula-to-C translator available at directory.fsf.org/project/cim/.

**Single Assignment C (SAC):** A purely functional language designed for high performance computing on array-based data [Sch03]. Developed by Sven-Bodo Scholz and associates at University of Hertfordshire and several other institutions beginning in 1994. Similar in spirit to Sisal, but with syntax based as heavily as possible on C. On-line resources at www.sac-home.org/.

**Sisal:** A functional language with “imperative-style” syntax. Developed by James McGraw and associates at Lawrence Livermore National Laboratory in the early to mid-1980s [PC090, Can92]. Intended primarily for high-performance scientific computing, with automatic parallelization. A descendant of the dataflow language Val [McG82]. No longer under development at LLNL; available open-source from sisal.sourceforge.net/.

**Smalltalk:** Considered by many to be the quintessential object-oriented language. Developed by Alan Kay, Adele Goldberg, Dan Ingalls, and associates at the Xerox Palo Alto Research Center throughout the 1970s, culminating in the Smalltalk-80 language [GR89]. Anthropomorphic programming model based on “messages” between active objects. On-line resources at smalltalk.org/.

**SML:** See ML.

**Snobol:** Developed by Ralph Griswold and associates at Bell Labs in the 1960s [GPP71], culminating in SNOBOL4. Intended primarily for processing character strings. Included an extremely rich set of string-manipulating primitives and a novel control-flow mechanism based on the notions of success and failure. On-line archive at snobol4.org/.

**SR**: Concurrent programming language developed by Greg Andrews and colleagues at the University of Arizona in the 1980s [A093]. Integrated not only sequential and concurrent programming but also shared memory, semaphores, message passing, remote procedures, and rendezvous into a single conceptual framework and simple syntax. On-line archive at cs.arizona.edu/sr/.

**Swift**: Dynamic object-oriented language developed by Apple as a successor to Objective-C. Includes garbage collection, local type inference, array bounds checking, associative arrays, tuples, first class lambda expressions with unlimited extent, generics, and both value and reference variables of object type. On-line resources at developer.apple.com/swift/.

**Tcl/Tk**: Tool command language (pronounced “tickle”). Scripting language designed by John Ousterhout in the late 1980s [Ou94, WJH03]. Keyword-based syntax resembles Unix command-line invocations and switches; punctuation is relatively spare. Uses dynamic scoping. Supports reflection, recursive invocation of interpreter. Tk (pronounced “tee-kay”) is a set of Tcl commands for graphical user interface (GUI) programming. Designed by Ousterhout as an extension to Tcl, Tk has also been embedded in Ruby, Perl, and several other languages. On-line resources at tcl.tk/.

**Turing**: Derived from Euclid by Richard Holt and associates at the University of Toronto in the early 1980s [HMRC88]. Originally intended as a pedagogical language, but could be used for a wide range of applications. Descendants, also developed by Holt’s group, include Turing Plus and Object-Oriented Turing.

**XSL**: Extensible Stylesheet Language, standardized by the World Wide Web Consortium. Serves as the standard stylesheet language for XML (Extensible Markup Language), the standard for self-descriptive tree-structured data, of which XHTML is a dialect. Includes three substandards: XSLT (XSL Transformations) [Wor14], which specifies how to translate from one dialect of XML to another; XPath [Wor07], used to name elements of an XML document; and XSL-FO (XSL Formatting Objects) [Wor06b], which specifies how to format documents. XSLT, though highly specialized to the transformation of XML, is a Turing complete programming language [Kep04]. Standards and additional resources at w3.org/Style/XSL/.

This page intentionally left blank

## Language Design and Language Implementation

Throughout this text, we have had occasion to remark on the many connections between language design and language implementation. Some of the more direct connections have been highlighted in separate sidebars. We list those sidebars here.

### Chapter 1: Introduction

- 1.1 Introduction 10
- 1.2 Compiled and interpreted languages 18
- 1.3 The early success of Pascal 22
- 1.4 Powerful development environments 25

### Chapter 2: Programming Language Syntax

- 2.1 Contextual keywords 46
- 2.2 Formatting restrictions 48
- 2.3 Nested comments 55
- 2.4 Recognizing multiple kinds of token 63
- 2.5 Longest possible tokens 64
- 2.6 The dangling else 81
- 2.7 Recursive descent and table-driven LL parsing 86

### Chapter 3: Names, Scopes, and Bindings

- 3.1 Binding time 117
- 3.2 Recursion in Fortran 119
- 3.3 Mutual recursion 131
- 3.4 Redeclarations 134
- 3.5 Modules and separate compilation 140
- 3.6 Dynamic scoping 143
- 3.7 Pointers in C and Fortran 146
- 3.8 User-defined operators in OCaml 149
- 3.9 Binding rules and extent 156
- 3.10 Functions and function objects 161
- 3.11 Generics as macros 163
- 3.12 Separate compilation C-41

### Chapter 4: Semantic Analysis

- 4.1 Dynamic semantic checks 182
- 4.2 Forward references 193
- 4.3 Attribute evaluators 198

### Chapter 5: Target Machine Architecture

- 5.2 The processor/memory gap C-62
- 5.3 How much is a megabyte? C-66
- 5.4 Delayed branch instructions C-90
- 5.5 Delayed load instructions C-92
- 5.6 In-line subroutines C-97
- 5.1 Pseudo-assembly notation 218

### Chapter 6: Control Flow

- 6.1 Implementing the reference model 232
- 6.2 Safety versus performance 241
- 6.3 Evaluation order 242
- 6.4 Cleaning up continuations 250
- 6.5 Short-circuit evaluation 255
- 6.6 Case statements 259
- 6.7 Numerical imprecision 264
- 6.8 "for loops" 267
- 6.9 "True" iterators and iterator objects 270
- 6.10 Normal-order evaluation 282
- 6.11 Nondeterminancy and fairness C-114

### Chapter 7: Type Systems

- 7.1 Systems programming 299
- 7.2 Dynamic typing 300
- 7.3 Multilingual character sets 306
- 7.4 Decimal types 307
- 7.5 Multiple sizes of integers 309
- 7.6 Nonconverting casts 319
- 7.7 Type classes for overloaded functions in Haskell 329
- 7.8 Unification 331
- 7.9 Generics in ML 334
- 7.10 Overloading and polymorphism 336
- 7.11 Why erasure? C-127

### Chapter 8: Composite Types

- 8.1 Struct tags and typedef in C and C++ 353
- 8.2 The order of record fields 356
