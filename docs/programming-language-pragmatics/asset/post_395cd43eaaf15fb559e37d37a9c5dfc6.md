
- 14.33 Adder web form with a PHP script 732
- 14.34 Self-posting Adder web form 732
- 14.35 Adder web form in JavaScript 734
- 14.36 Embedding an applet in a web page 735
- 14.81 Content versus presentation in HTML C.258
- 14.82 Well-formed XHTML C.259
- 14.83 XHTML to display a favorite quote C.261
- 14.84 XPath names for XHTML elements C.262
- 14.85 Creating a reference list with XSLT C.262

# Innovative Features

- 14.37 Scoping rules in Python 740
- 14.38 Superassignment in R 740
- 14.39 Static and dynamic scoping in Perl 741
- 14.40 Accessing globals in Perl 742
- 14.41 Basic operations in POSIX REs 744
- 14.42 Extra quantifiers in POSIX REs 744
- 14.43 Zero-length assertions 744
- 14.44 Character classes 744
- 14.45 The dot ( . ) character 745
- 14.46 Negation and quoting in character classes 745
- 14.47 Predefined POSIX character classes 745
- 14.48 Character matching in Perl 745
- 14.49 RE matching in Perl 746
- 14.50 RE substitution in Perl 746
- 14.51 Trailing modifiers on RE matches 746
- 14.52 Greedy and minimal matching 748
- 14.53 Minimal matching of HTML headers 748
- 14.54 Variable interpolation in extended REs 748
- 14.55 Variable capture in extended REs 749
- 14.56 Backreferences in extended REs 750
- 14.57 Deciding a floating-point literal implicitly 750
- 14.58 Implicit capture of prefix, match, and suffix 750
- 14.59 Coercion in Ruby and Perl 751
- 14.60 Coercion and context in Perl 751
- 14.61 Explicit conversion in Ruby 752
- 14.62 Perl arrays 753
- 14.63 Perl hashes 753
- 14.64 Arrays and hashes in Python and Ruby 754
- 14.65 Array access methods in Ruby 755
- 14.66 Tuples in Python 755
- 14.67 Sets in Python 755
- 14.68 Container types in PHP, Tcl, and Python 755
- 14.69 Multidimensional arrays in Python and other languages 755
- 14.70 Scalar and list context in Perl 756
- 14.71 Using wantarray to determine calling context 757
- 14.72 A simple class in Perl 757
- 14.73 Invoking methods in Perl 758

- 14.74 Inheritance in Perl 759
- 14.75 Inheritance via use base 759
- 14.76 Prototypes in JavaScript 760
- 14.77 Overriding instance methods in JavaScript 761
- 14.78 Inheritance in JavaScript 761
- 14.79 Constructors in Python and Ruby 762
- 14.80 Naming class members in Python and Ruby 762

# Chapter 15: Building a Runnable Program

# Back-End Compiler Structure

- 15.1 Phases of compilation 776
- 15.2 GCC program abstract syntax tree (preprocess) 776

# Intermediate Forms

- 15.3 Intermediate forms in Figure 15.1 781
- 15.19 GCD program in GIMPLE C.273
- 15.20 An RTL insn sequence C.276
- 15.4 Computing Heron's formula 783

# Code Generation

- 15.5 Simpler compiler structure 784
- 15.6 An attribute grammar for code generation 785
- 15.7 Stack-based register allocation 787
- 15.8 GCC program target code 788

# Address Space Organization

- 15.9 Linux address space layout 792

# Assembly

- 15.10 Assembly as a final compiler pass 792
- 15.11 Direct generation of object code 794
- 15.12 Compassing nops 794
- 15.13 Relative and absolute branches 794
- 15.14 Pseudoconstructions 795
- 15.15 Assembler directives 795
- 15.16 Encoding of addresses in object files 796

# Linking

- 15.17 Static linking 798
- 15.18 Cucksmashing headers for consistency 799
- 15.21 PIC under x86/Linux C.280
- 15.22 PC-relative addressing on the x86 C.282
- 15.23 Dynamic linking in Linux on the x86 C.282

# Chapter 16: Run-Time Program Management

- 16.1 The CLI as a run-time system and virtual machine 807

# Virtual Machines

- 16.2 Constants for "Hello, world" 813
- 16.3 Bytecode for a list insert operation 818
- 16.9 Generics in the CLR and JVM C.291
- 16.40 CIL for a list insert operation C.292

# Late Binding of Machine Code

- 16.4 When is in-lining safe? 824
- 16.5 Speculative optimization 825
- 16.6 Dynamic compilation in the CLR 826
- 16.7 Dynamic compilation in CMU Common Lisp 827

# Inspection/Introspection

- 16.18 Finding the concrete type of a reference variable 837
- 16.19 What not to do with reflection 838
- 16.20 Java class-naming conventions 838
- 16.21 Getting information on a particular class 839
- 16.22 Getting the methods of a Java class 839
- 16.23 Calling a method with reflection 840
- 16.24 Reflection facilities in Ruby 841
- 16.25 User-defined annotations in Java 842
- 16.26 User-defined annotations in C# 842
- 16.27 javac 842
- 16.28 Intercomponent communication 843
- 16.29 Attributes for LINQ 843
- 16.30 The Java Modeling Language 844
- 16.31 Java annotation processors 845
- 16.32 Setting a breakpoint 847
- 16.33 Hardware breakpoints 847
- 16.34 Setting a watchpoint 847
- 16.35 Stack unwinding 848
- 16.36 Call graph profiling 848
- 16.37 Finding basic blocks with low IPC 849
- 16.38 Hardware performance counters 849

# Chapter 17: Code Improvement

- 17.1 Code improvement phases C.299
- 17.2 Elimination of redundant loads and stores C.301
- 17.3 Constant folding C.301
- 17.4 Constant propagation C.301
- 17.5 Common subexpression elimination C.302
- 17.6 Copy propagation C.302
- 17.7 Strength reduction C.302
- 17.8 Elimination of useless instructions C.303
- 17.9 Exploitation of the instruction set C.303
- 17.10 The combinations subroutine C.305
- 17.11 Syntax tree and naive control flow graph C.305
- 17.12 Result of local redundancy elimination C.310
- 17.13 Conversion to SSA form C.313
- 17.14 Value numbering C.313
- 17.15 Data-flow equations for available expressions C.317
- 17.16 Fixed point for available expressions C.317
- 17.17 Result of global common subexpression elimination C.318
- 17.18 Edge splitting transformations C.319
- 17.19 Data flow equations for live variables C.321
- 17.20 Fixed point for live variables C.321
- 17.21 Data flow equations for reaching definitions C.324
- 17.22 Result of hoisting loop invariants C.325
- 17.23 Induction variable strength reduction C.325
- 17.24 Induction variable elimination C.326
- 17.25 Result of induction variable optimization C.326
- 17.26 Remaining pipeline delays C.329
- 17.27 Value dependence DAG C.329
- 17.28 Result of instruction scheduling C.331
- 17.29 Loop unrolling C.332
- 17.30 Result of software pipelining C.333
- 17.31 Loop interchange C.337
- 17.32 Loop tiling (blocking) C.337
- 17.33 Loop distribution C.339
- 17.34 Loop fusion C.339
- 17.35 Obtaining a perfect loop nest C.339
- 17.36 Loop-carried dependences C.340
- 17.37 Loop reversal and interchange C.341
- 17.38 Loop skewing C.341
- 17.39 Loop-granular parallelization C.343
- 17.40 Strip mining C.343
- 17.41 Live ranges of virtual registers C.344
- 17.42 Register coloring C.344
- 17.43 Optimized combinations subroutine C.346

This page intentionally left blank

# Bibliography

[ACD'96] Cristiana Amza, Alan L. Cox, Sandhya Dwarkadas, Pete Keleher, Honghui Lu, Ramakrishnan Rajamony, Weimin Yu, and Willy Zwaenepoel. TreadMarks: Shared memory computing on networks of workstations. _IEEE Computer_, 29(2):18–28, February 1996.

[Ado90] Adobe Systems, Inc. _PostScript Language Reference Manual_. Addison-Wesley, Reading, MA, second edition, 1990.

[AF84] Krzysztof R. Apt and Nissim Francez. Modeling the distributed termination convention of CSP. _ACM Transactions on Programming Languages and Systems_, 6(3):370–379, July 1984.

[AFG'05] Matthew Arnold, Stephen J. Fink, David Grove, Michael Hind, and Peter F. Sweeney. A survey of adaptive optimization in virtual machines. _Proceedings of the IEEE_, 93(2):449–466, February 2005.

[AG96] Sarita V. Adve and Kourosh Gharachorloo. Shared memory consistency models: A tutorial. _IEEE Computer_, 29(12):66–76, December 1996.

[AG05] David Abrahams and Aleksey Gurtovoy. _C++ Template Metaprogramming: Concepts, Tools, and Techniques from Boost and Beyond_. Addison-Wesley, Boston, MA, 2005.

[AG06] Ken Arnold and James Gosling. _The Java Programming Language_. Addison-Wesley Professional, fourth edition, 2006.

[AH95] Ole Agesen and Urs Hölzle. Type feedback v. concrete type inference: A comparison of optimization techniques for object-oriented languages. In _Proceedings of the Tenth ACM SIGPLAN Conference on Object-Oriented Programming Systems, Languages, and Applications_, pages 91–107, Austin, TX, October 1995.

[AK02] Randy Allen and Ken Kennedy. _Optimizing Compilers for Modern Architectures: A Dependence-Based Approach_. Morgan Kaufmann, San Francisco, CA, 2002.

[AKVM88] Alfred V. Aho, Brian W. Kernighan, and Peter J. Weinberger. _The AWK Programming Language_. Addison-Wesley, Reading, MA, 1988.

[All69] Frances E. Allen. Program optimization. _Annual Review in Automatic Programming_, 5:239–307, 1969.

[ALSU07] Alfred V. Aho, Monica S. Lam, Ravi Sethi, and Jeffrey D. Ullman. _Compilers: Principles, Techniques, and Tools_. Addison-Wesley, Boston, MA, second edition, 2007.

[Ame78] American National Standards Institute, New York, NY. _Programming Language Minimal BASIC_, 1978. ANSI X3.60–1978.

[Ame83] American National Standards Institute, New York, NY. _Reference Manual for the Ada Programming Language_, January 1983. ANSI/MIL 1815 A–1983.

[Ame90] American National Standards Institute, New York, NY. _Programming Language C_, 1990. ANSI/ISO 9899–1990 (revision and redesignation of ANSI X3.159–1989).

[Ame96a] American National Standards Institute, New York, NY. _Information Technology—Programming Language REXX_, 1996. ANSI INCITS 274–1996/AMD1–2000 (R2001).

[Ame96b] American National Standards Institute, New York, NY. _Programming Language—Common Lisp_, 1996. ANSI X3.226–1994. Available at lispworks.com/documentation/common-lisp.hyper.

[AOR93] Gregory R. Andrews and Ronald A. Olsson. _The SR Programming Language: Concurrency in Practice_. Benjamin/Cummings, Redwood City, CA, 1993.

[App91] Andrew W. Appel. _Compiling with Continuations_. Cambridge University Press, Cambridge, England, 1991.
