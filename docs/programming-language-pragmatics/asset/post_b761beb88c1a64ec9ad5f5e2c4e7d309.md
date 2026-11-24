
- 8.13 The placement of variant fields C.141
- 8.3 Is [ an operator? 361
- 8.4 Array layout 370
- 8.5 Lower bounds on array indices 373
- 8.6 Implementation of pointers 378
- 8.7 Stack smashing 385
- 8.8 Pointers and arrays 386
- 8.9 Garbage collection 390
- 8.10 What exactly is garbage? 393
- 8.11 Reference counts versus tracing 396
- 8.12 car and cdr 399

## Chapter 9: Subroutines and Control Abstraction

- 9.8 Lexical nesting and displays C.164
- 9.9 Leveraging pc = r15 C.169
- 9.10 Executing code in the stack C.176
- 9.1 Hints and directives 420
- 9.2 In-lining and modularity 421
- 9.3 Parameter modes 424
- 9.11 Call by name C.181
- 9.12 Call by need C.182
- 9.4 Structured exceptions 446
- 9.5 setjmp 449
- 9.6 Threads and coroutines 452
- 9.7 Coroutine stacks 453

## Chapter 10: Data Abstraction and Object Orientation

- 10.1 What goes in a class declaration? 476
- 10.2 Containers/collections 484
- 10.3 The value/reference tradeoff 498
- 10.4 Initialization and assignment 501
- 10.5 Initialization of "expanded" objects 502
- 10.6 Reverse assignment 511
- 10.7 The fragile base class problem 512
- 10.8 The cost of multiple inheritance C.197

## Chapter 11: Functional Languages

- 11.1 Iteration in functional programs 546
- 11.2 Equality and ordering in SML and Haskell 554
- 11.3 Type Equivalence in OCaml 560
- 11.4 Lazy evaluation 570
- 11.5 Monads 575
- 11.6 Higher-order functions 577
- 11.7 Side effects and compilation 582

## Chapter 12: Logic Languages

- 12.1 Homiconic languages 608
- 12.2 Reflection 611
- 12.3 Implementing logic 613
- 12.4 Alternative search strategies 614

## Chapter 13: Concurrency

- 13.1 What, exactly, is a processor? 632
- 13.2 Hardware and software communication 636
- 13.3 Task-parallel and data-parallel computing 643
- 13.4 Counterintuitive implementation 646
- 13.5 Monitor signal semantics 672
- 13.6 The nested monitor problem 673
- 13.7 Conditional critical regions 674
- 13.8 Condition variables in Java 677
- 13.9 Side-effect freedom and implicit synchronization 685
- 13.10 The semantic impact of implementation issues C-241
- 13.11 Emulation and efficiency C-243
- 13.12 Parameters to remote procedures C-250

## Chapter 14: Scripting Languages

- 14.1 Compiling interpreted languages 702
- 14.2 Canonical implementations 703
- 14.3 Built-in commands in the shell 707
- 14.4 Magic numbers 712
- 14.5 JavaScript and Java 736
- 14.6 How far can you trust a script? 737
- 14.14 W3C and WHATWG C-260
- 14.7 Thinking about dynamic scoping 742
- 14.8 The grep command and the birth of Unix tools 744
- 14.9 Automata for regular expressions 746
- 14.10 Compiling regular expressions 749
- 14.11 Typeglobs in Perl 754
- 14.12 Executable class declarations 763
- 14.13 Worse Is Better 764

## Chapter 15: Building a Runnable Program

- 15.1 Postscript 783
- 15.2 Type checking for separate compilation 799

## Chapter 16: Run-Time Program Management

- 16.1 Run-time systems 808
- 16.2 Optimizing stack-based IF 812
- 16.3 Verification of class files and bytecode 820
- 16.7 Assuming a just-in-time compiler C-287
- 16.8 References and pointers C-290
- 16.4 Emulation and interpretation 830
- 16.5 Creating a sandbox via binary rewriting 835
- 16.6 DRAFT 846

## Chapter 17: Code Improvement

- 17.1 Peephole optimization C-303
- 17.2 Basic blocks C-304
- 17.3 Common subexpressions C-309
- 17.4 Pointer analysis C-310
- 17.5 Loop invariants C-324
- 17.6 Control flow analysis C-325

This page intentionally left blank

## Numbered Examples

### Chapter 1: Introduction
- 1.1 GCD program in x86 machine language 5
- 1.2 GCD program in x86 assembler 5

### The Art of Language Design

### The Programming Language Spectrum
- 1.3 Classification of programming languages 11
- 1.4 GCD function in C 13
- 1.5 GCD function in OCaml 13
- 1.6 GCD rules in Prolog 13

### Why Study Programming Languages?

### Compilation and Interpretation
- 1.7 Pure compilation 17
- 1.8 Pure compilation 17
- 1.9 Pure interpretation 17
- 1.10 Mixing compilation and interpretation 18
- 1.10 Preprocessing 19
- 1.11 Library management and linking 19
- 1.12 Post-compilation assembly 20
- 1.13 The C preprocessor 20
- 1.14 Source-to-source translation 20
- 1.15 Bootstrapping 21
- 1.16 Compiling interpreted languages 23
- 1.17 Dynamic and just-in-time compilation 23
- 1.18 Microcode (firmware) 24

### Programming Environments

### An Overview of Compilation
- 1.19 Phases of compilation and interpretation 26
- 1.20 GCD program in C 28
- 1.21 GCD program tokens 28
- 1.22 Context-free grammar and parsing 28
- 1.23 GCD program parse tree 29
- 1.24 GCD program abstract syntax tree 33
- 1.25 Interpreting the syntax tree 33
- 1.26 GCD program assembly code 34
- 1.27 GCD program optimization 36

### Chapter 2: Programming Language Syntax
- 2.1 Syntax of Arabic numerals 43

### Specifying Syntax: Regular Expressions and Context-Free Grammars
- 2.2 Lexical structure of C11 45
- 2.3 Syntax of numeric constants 46
- 2.4 Syntactic nesting in expressions 48
- 2.5 Extended BNF (EBNF) 49
- 2.6 Derivation of slope * x + intercept 50
- 2.7 Parse trees for slope * x + intercept 51
- 2.8 Expression grammar with precedence and associativity 52

### Scanning
- 2.9 Tokens for a calculator language 54
- 2.10 An ad hoc scanner for calculator tokens 54
- 2.11 Finite automaton for a calculator scanner 55
- 2.12 Constructing an NFA for a given regular expression 58
- 2.13 NFA for d* . ( d | d ) . d* 59
- 2.14 DFA for d* . ( d | d ) . d* 60
- 2.15 Minimal DFA for d* . ( d | d ) . d* 60
- 2.16 Nested case statement automaton 62
- 2.17 The nontrivial prefix problem 64
- 2.18 Look-ahead in Fortran scanning 64
- 2.19 Table-driven scanning 65

### Parsing
- 2.20 Top-down and bottom-up parsing 70
- 2.21 Bounding space with a bottom-up grammar 72
- 2.22 Top-down grammar for a calculator language 73
- 2.23 Recursive descent parser for the calculator language 75
- 2.24 Recursive descent parse of a "sum and average" program 75
- 2.25 Left recursion 79
- 2.26 Common prefixes 79
- 2.27 Eliminating left recursion 80
- 2.28 Left factoring 80
- 2.29 Parsing a "dangling else" 80
- 2.30 "Dangling else" program bug 81
- 2.31 End markers for structured statements 81
- 2.32 The need for elseif 82
- 2.33 Driver and table for top-down parsing 82
- 2.34 Table-driven parse of the "sum and average" program 83
- 2.35 Predict sets for the calculator language 84
- 2.36 Predict sets for an id list 90
- 2.37 Bottom-up grammar for the calculator language 90
- 2.38 Bottom-up parse of the "sum and average" program 91
- 2.39 CFSM for the bottom-up calculator grammar 95
- 2.40 Example productions in the bottom-up calculator grammar 95
- 2.41 CFSM with epsilon productions 101
- 2.42 A syntax error in C 102
- 2.43 Syntax error in C (reprise) C-1
- 2.44 The problem with panic mode C-1
- 2.45 Phrase-level recovery in recursive descent C-2
- 2.46 Cascading syntax errors C-3
- 2.47 Recovering cascading errors with context-specific lookahead C-4
- 2.48 Recursive descent with full phrase-level recovery C-4
- 2.49 Exceptions in a recursive descent parser C-5
- 2.50 Error production for "; else" C-6
- 2.51 Insertion-only repair in FMQ C-8
- 2.52 FMQ with deletions C-8
- 2.53 Panic mode in yacc/bison C-11
- 2.54 Panic mode with statement terminators C-11
- 2.55 Phrase-level recovery in yacc/bison C-11

### Theoretical Foundations
- 2.56 Formal DFA for d*( d | d )* C-14
- 2.57 Reconstructing a regular expression for the decimal string DFA C-15
- 2.58 A regular language with a large minimal DFA C-16
- 2.59 Exponential DFA blow-up C-16
- 2.60 "0*" is not a regular language C-19
- 2.61 Separation of grammar classes C-20
- 2.62 Separation of language classes C-20

### Chapter 3: Names, Scopes, and Bindings

### The Notion of Binding Time

### Object Lifetime and Storage Management
- 3.1 Static allocation of local variables 119
- 3.2 Layout of the run-time stack 120
- 3.3 External fragmentation in the heap 122

### Scope Rules
- 3.4 Static variables in C 127
- 3.5 Nested scopes 128
- 3.6 Static chains 130
- 3.7 A "gotcha" in declare-before-use 131
- 3.8 Whole-block scope in C# 132
- 3.9 "Local if written" in Python 132
- 3.10 Declaration order in Scheme 132
- 3.11 Declarations vs definitions in C 133
- 3.12 Inner declarations in C 134
- 3.13 Pseudovariables numbers as a motivation for Modules 136
- 3.14 Pseudorandom number generator in C++ 137
- 3.15 Module as "manager" for a type 138
- 3.16 A pseudorandom number generator type 140
- 3.17 Modules and classes in a large application 142
- 3.18 Static vs dynamic scoping 143
- 3.19 Run-time errors with dynamic scoping 144

### Implementing Scope
- 3.45 The Leblanc-Cook symbol table C-27
- 3.46 Symbol table for a sample program C-28
- 3.47 A-list lookup in Lisp C-31
- 3.48 Central reference table C-33
- 3.49 A-list closures C-33

### The Meaning of Names within a Scope
- 3.20 Aliasing with parameters 146
- 3.21 Aliases and code improvement 146
- 3.22 Overloaded enumeration constants in Ada 147
- 3.23 Resolving ambiguous overloads 147
- 3.24 Overloading in C++ 148
- 3.25 Operator overloading in Ada 148
- 3.26 Operator overloading in C++ 148
- 3.27 Infix operators in Haskell 149
- 3.28 Overloading with type classes 149
- 3.29 Printing objects of multiple types 150
