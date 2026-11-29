2003a) for C contains 84,546 test cases in 157,000 lines of source. A study by Jones[693] investigated the completeness and correctness of the ACVS. Ciechanowicz[238] did the same for the Pascal validation suite. Most formal validation concentrates on language syntax and semantics. Some vendors also offer automated expression generators for checking the correctness of the generated machine code (by generating various combinations of operators and operands whose evaluation delivers a known result, which is checked by translating and executing the generated program). Wichmann[1491] describes experiences using one such generator.

# ### Other Languages

Most other standardized languages are targeted at a hosted environment.

Some language specifications support different levels of conformance to the standard. For instance, Cobol has three implementation levels, as does SQL (Entry, Intermediate, and Full). In the case of Cobol and Fortran, this approach was needed because of the technical problems associated with implementing the full language on the hosts of the day (which often had less memory and processing power than modern hand calculators).

The Ada language committee took the validation of translators seriously enough to produce a standard: ISO/IEC 18009:1999 Information technology— Programming languages— Ada: Conformity assessment of a language processor. This standard defines terms, and specifies the procedures and processes that should be followed. An Ada Conformity Assessment Test Suite is assumed to exist, but nothing is said about the attributes of such a suite.

The POSIX Committee, SC22/WG15, also defined a standard for measuring conformance to its specifications. In this case they[630] attempted to provide a detailed top-level specification of the tests that needed to be performed. Work on this conformance standard was hampered by the small number of people, with sufficient expertise, willing to spend time writing it. Experience also showed that vendors producing POSIX test suites tended to write to the requirements in the conformance standard, not the POSIX standard. Lack of resources needed to update the conformance standard has meant that POSIX testing has become fossilized.

A British Standard dealing with the specification of requirements for Fortran language processors[175] was published, but it never became an ISO standard.

Java was originally designed to run in what is essentially a freestanding environment.

# ### Common Implementations

The extensive common ground that exists between different hosted implementations does not generally exist within freestanding implementations. In many cases programs intended to be executed in a hosted environment are also translated in that environment. Programs intended for a freestanding environment are rarely translated in that environment.

conforming hosted implementation

> > *A conforming hosted implementation shall accept any strictly conforming program.*

# ### Commentary

**translation limits:** 276 identifiers with external linkage in one translation unit, 127 identifiers with block scope declared in one block, 1024 macro identifiers simultaneously defined in one translation unit, 31 parameters in one function definition, 127 arguments in one function call, 31 parameters in one macro definition, 127 arguments in one macro invocation, 4095 characters in a logical source line, 4095 characters in a string literal, 65535 bytes in an object, 15 nesting levels for #include, 1023 case labels for a switch statement, 1023 members in a single structure or union, 1023 enumeration constants in a single enumeration, 63 levels of nested structure or union definitions in a single struct-declaration-list.

This is a requirement on the implementation. Another requirement on the implementation deals with limits. This requirement does not prohibit an implementation from accepting programs that are not strictly conforming.

A strictly conforming program can use any feature of the language or library. This requirement is stating that a conforming hosted implementation shall implement the entire language and library, as defined by the standard (modulo those constructs that are conditional).

# ### C++

No such requirement is explicitly specified in the C++ Standard.

# ### Example

Is a conforming hosted implementation required to translate the following translation unit?