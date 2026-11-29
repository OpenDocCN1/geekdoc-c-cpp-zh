
```c
inline void f(void)
{
 static int total;
 total++;
}
```

the call to the function f within file_1.c could result in the inline function defined in that source file being invoked, while the call in file_2.c could result in the inline function defined in that source file being invoked. C has a very loose model for handling translation of separate source files, a translator is not required to have knowledge of the contents of file_1.c when it is translating file_2.c and vice versa. In the above case storage for two copies of total will be created and independently referenced. This is likely to be surprising to developers who carefully ensure that only one definition of f exists.

The requirements in this constraint prevent developers being surprised by this case and do not require any separate source file translation techniques beyond those currently required of a translator.

```c
inline void f(void)
{
 static const int magic = 42;
}
```

## Rationale

Therefore, the following example might not behave as expected.

```c
inline const char *saddr(void)
{
 static const char name[] = "saddr";
 return name;
}

int compare_name(void)
{
 return saddr() == saddr(); // unspecified behavior
}
```

Since the implementation might use the inline definition for one of the calls to saddr and use the external definition for the other, the equality operation is not guaranteed to evaluate to 1 (true). This shows that static objects defined within the inline definition are distinct from their corresponding object in the external definition. This motivated the constraint against even defining a non-const object of this type.

## C++

The C++ Standard does not contain an equivalent prohibition.

> A static local variable in an extern inline function always refers to the same object.

The C++ Standard does not specify any requirements involving a static local variable in a static inline function. Source developed using a C++ translator may contain inline function definitions that would cause a constraint violation if processed by a C translator.

## Coding Guidelines

The guideline recommendation dealing with identifiers at file scope that are referenced in more than one source file is applicable here.

1525 In a hosted environment, the inline function specifier shall not appear in a declaration of main.

### Commentary
An implementation may associate special properties with the function called on program startup. In a hosted environment the name of the function called at program startup is known (i.e., main). While in a freestanding environment the name of this function is not known (it is implementation-defined).

### C++
A program that declares main to be inline or static is ill-formed.

A program, in a freestanding environment, which includes a declaration of the function main (which need not exist in such an environment) using the inline function specifier will result in a diagnostic being issued by a C++ translator.

## Semantics

1526 A function declared with an inline function specifier is an inline function.

### Commentary
This defines the term inline function, which is a commonly used term, by developers, in many languages.

1527 The function specifier may appear more than once;

### Commentary
This permission is consistent with that given for type qualifiers.

### C++
The C++ Standard does not explicitly specify this case (which is supported by its syntax).

## Coding Guidelines

The coding guideline issues for function specifiers occurring more than once are different from those for type qualifiers. There is a single function specifier and the context in which it occurs creates few rationales for the need of more than one to appear. However, while multiple function specifiers might be considered unusual there does not appear to be any significant benefit in a guideline recommendation against this usage.

1528 the behavior is the same as if it appeared only once.

### Commentary
This is consistent with type qualifiers.

1529 Making a function an inline function suggests that calls to the function be as fast as possible.

### Commentary
The inline specifier is a hint from the developer to the translator. The 1970s gave us the register keyword and the 1990s to have given us the inline keyword. In both eras commercially usable translation technology was not up to automating the necessary functionality from developers to inline and assistance from developers was the solution adopted. Published figures on translators that automatically decide which functions to inline[218, 328, 354] show total program execution time reductions of around 2% to 8%. The latest research on inlining[1482] has not significantly improved on these program execution time reductions, but it does not seem to cause the large increase in executable program size seen in earlier work, and the translation overhead associated with deducing what to inline has been reduced.

The complexity of selecting which functions to inline, to minimize a program’s execution time while keeping the size of the program image below some maximum limit and the size of individual functions below some maximum limit, is known to be at least NP-complete.[1222]

Developers often believe that function calls take a long time to execute (relative to other instructions). While this might have been true 20 years ago, it is rarely true today. Processor designers have invested significant resources in speeding up the calling of functions (call instructions have been simplified, no complicated VAX type instructions[287] and branch prediction is applied to the call/return instructions, helping to minimize stalls of the instruction pipeline). See Davidson[328] for a performance comparison of the effect of inline across four different processors.

On modern processors the time taken to execute a call or return instruction is usually less than that required to execute a multiply (although it may slow the execution of other instructions because of a stalled pipeline or failed branch prediction), it can even be as fast as an add instruction. The relative unimportance of call/return instruction performance is shown both by situations where a dramatic decrease in execution time has little impact on overall program performance[1468] and the fact that putting duplicate sections of code in a translator created function is treated as a potentially worthwhile speed optimization.[797] The impact of using separate functions, rather than inlined code, is in areas other than the call/return instruction execution overhead. They include instruction cache, register usage, and the characteristics of memory (locals on the stack) accesses.

It often comes as a surprise to developers that use of the register storage class can slow a program down. The same is also true of the inline function specifier; its use can slow a program down (although the situations where this occurs appear to be less frequent than for the register storage class). Degradations in performance due to an increase in page swapping (on hosts with limited storage) or an increase in program size causing a decrease in the number of cache hits are the most commonly seen reasons. One published report[278] (Fortran source) found that a lack of sophisticated dependency analysis in the translator meant that it had to make worst-case assumptions in a critical loop that did not apply in the non-inlined source. Even when inline is used intelligently (based on execution counts of function calls) improvements in performance can vary significantly, depending on the characteristics of the source code and on the architecture of the host processor.[328,354]

## C++

The C++ Standard gives an implementation technique, not a suggestion of intent:

> The inline specifier indicates to the implementation that inline substitution of the function body at the point of call is to be preferred to the usual function call mechanism.

Such wording does not prevent C++ implementors interpreting the function specifier in the C Standard sense (by, for instance, giving instructions to the hardware memory manager to preferentially keep a function’s translated machine code in cache).

## Common Implementations

A parallel can be drawn with the hint provided by the register storage class. To what extent will an implementation unconditionally follow the suggestion provided by the appearance of the inline function specifier on a function definition, ignore it completely (performing its own analysis of program behavior to deduce which function calls should be inlined[218]), or implement some half-way point? Support for this keyword is new in C99 and there are still too few implementations supporting it to be able to spot any trends.

Although inlining is thought of in terms of speeding up the call itself, removing the machine instruction that performs the call is often the smallest saving made. Other savings are obtained from the removal of the interfacing machine code that saves and restores registers across the call, and the code for creating a new stack frame and restoring the old one on return (Davidson[328] gives equations for making various cost/benefit decisions and compares predicted behavior against results obtained from four different processors).

Inlining can also have effects beyond the immediate point of call. Many translators treat a single function as the unit of optimization, making worst-case assumptions about. Inlining a
