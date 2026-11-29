Prior to the invention of desktop computers and even before the spread of minicomputers, when translation requests had to be submitted as a batch job, vendors found it worthwhile investing effort in sophisticated syntax error recovery.[128, 34] The turnaround of a batch-processing system being sufficiently long (in the past, several hours was not considered unusual) that anything a translator could do to repair simple developer typing mistakes, in order to obtain a successful program build, was very welcome. Once the turnaround time on submitting source for translation became almost instantaneous, by providing developers with direct access to a computer, customer demand for sophisticated syntax error recovery disappeared.

Commonly recovered semantic errors include the use of undeclared objects (many implementations recover by declaring them with type int) or missing structure members (adding them to the structure type is a common recovery strategy).

# Coding Guidelines

A guideline recommendation of the form “The translated output from an invalid program shall never be executed in a production environment.” is outside the scope of the guidelines.

# 5.1.2.2.1 Program startup

162 The function called at program startup is named main.

# Commentary

That is, the user-defined function called at program startup. This function must have external linkage (it is possible for a translation unit to declare a function or object, called main, with internal linkage). There is no requirement that the function appear in a source file having a specific name.

# Other Languages

> > A Java Machine starts execution by invoking the method main of some specified class, ...

In Fortran and Pascal the function called on startup is defined using the keyword PROGRAM.

# Common Implementations

Implementations use a variety of techniques to start executing a program image. These usually involve executing some internal, implementation-specific, function before main is called. The association between this internal function and main is usually made at link-time by having the internal function make a call to main, which is resolved by the linker in the same way as other function calls.

# Coding Guidelines

Having the function main defined in a source file whose name is the same as the name of the executable program is a commonly seen convention.

163 The implementation declares no prototype for this function.

# Commentary

There is no declaration of main in any system header, or internally within the translator. For this reason translators rarely check that the definition of main follows one of the two specifications given for it.

# Common Implementations

A function named main is usually treated like any other developer-defined function.

# Coding Guidelines

Because the implementation is not required to define a prototype for main no consistency checks need be performed against the definition of main written by the developer.

164 It shall be defined with a return type of int and with no parameters:

```
`int main(void) { /* ... */ }`
```