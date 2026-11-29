
the Committee does not seem to have made any obvious omissions of definitions of behavior. Those DRs that have been submitted to WG14, which have later turned out to be implicitly undefined behavior, have involved rather convoluted constructions. This specification for the omissions of an explicit definition is more of a catch-all rather than an intent to minimize wording in the standard (although your author has heard some Committee members express the view that it was never the intent to specify every detail).

shall 44 outside constraint

The term shall can also mean undefined behavior.

### C++

The C++ Standard does not define the status of any omission of explicit definition of behavior.

### Coding Guidelines

Is it worth highlighting omissions of explicit definitions of behavior in coding guidelines (the DRs in the record of response log kept by WG14 provides a confirmed source of such information)? Pointing out that the C Standard does not always fully define a construct may undermine developers' confidence in it, resulting in them claiming that a behavior was undefined because they could find no mention of it in the standard when a more thorough search would have located the necessary information.

### Example

The following quote is from Defect Report #017, Question 19 (raised against C90).

DR #017

> > X3J11 previously said, “The behavior in this case could have been specified, but the Committee has decided more than once not to do so. [They] do not wish to promote this sort of macro replacement usage.” I interpret this as saying, in other words, “If we don’t define the behavior nobody will use it.” Does anybody think this position is unusual?
> >
> > *Response*
> >
> > *If a fully expanded macro replacement list contains a function-like macro name as its last preprocessing token, it is unspecified whether this macro name may be subsequently replaced. If the behavior of the program depends upon this unspecified behavior, then the behavior is undefined.*
> >
> > For example, given the definitions:
> >
> > ```
> > #define f(a) a*g
> > #define g(a) f(a)
> > ```
> >
> > the invocation:
> >
> > ```
> > f(2)(9)
> > ```
> >
> > results in undefined behavior. Among the possible behaviors are the generation of the preprocessing tokens:
> >
> > ```
> > 2*f(9)
> > ```
> >
> > and
> >
> > ```
> > 2*9*g
> > ```
> >
> > **Correction**
> >
> > Add to subclause G.2, page 202:
> >
> > ```
> > -- A fully expanded macro replacement list contains a
> >    function-like macro name as its last preprocessing token (6.8.3).
> > ```

Subclause G.2 was the C90 annex listing undefined behavior. Different wording, same meaning, appears in annex J.2 of C99.

There is no difference in emphasis among these three;

### Commentary

It is not possible to write a construct whose behavior is more undefined than another construct, simply because of the wording used, or not used, in the standard.

### Coding Guidelines

There is nothing to be gained by having coding guideline documents distinguish between the different ways undefined behavior is indicated in the C Standard.

- (2) they all describe "behavior that is undefined".

88 A program that is correct in all other aspects, operating on correct data, containing unspecified behavior shall be a correct program and act in accordance with 5.1.2.3.

### Commentary

As pointed out elsewhere, any nontrivial program will contain unspecified behavior.

A wide variety of terms are used by developers to refer to programs that are not correct. The C Standard does not define any term for this kind of program.

Terms, such as fault and defect, are defined by various standards:

defect. See fault.

- error. (1) A discrepancy between a computed, observed, or measured value or condition and the true, specified, or theoretical correct value or condition.
- (2) Human action that results in software containing a fault. Examples include omission or misinterpretation of user requirements in a software specification, incorrect translation or omission of a requirement in the design specification. This is not the preferred usage.
- fault. (1) An accidental condition that causes a functional unit to fail to perform its required function.
- (2) A manifestation of an error(2) in software. A fault, if encountered, may cause a failure. Synonymous with bug.

![](img/6ea6e31db55f4232776e312caa41a33e_206_0.png)

ANSI/IEEE Std 729-1983. IEEE Standard Glossary of Software Engineering Terminology

ANSI/IAA R-013-1992. Recommended Practice for Software Reliability

> Software Reliability (1) The probability that software will not cause the failure of a system for a specified time under specified conditions. The probability is a function of the inputs to and use of the system, as well as a function of the existence of faults in the software. The inputs to the system determine whether existing faults, if any, are encountered. (2) The ability of a program to perform a required function under stated conditions for a stated period of time.

### C90

This statement did not appear in the C90 Standard. It was added in C99 to make it clear that a strictly conforming program can contain constructs whose behavior is unspecified, provided the output is not affected by the behavior chosen by an implementation.

### C++

Although this International Standard states only requirements on C++ implementations, those requirements are often easier to understand if they are phrased as requirements on programs, parts of programs, or execution of programs. Such requirements have the following meaning:

— If a program contains no violations of the rules of this International Standard, a conforming implementation shall, within its resource limits, accept and correctly execute that program.

“Correct execution” can include undefined behavior, depending on the data being processed; see 1.3 and 1.9.

Programs which have the status, according to the C Standard, of being *strictly conforming* or *conforming* have no equivalent status in C++.

### Common Implementations

A program's source code may look correct when mentally executed by a developer. The standard assumes that C programs are correctly translated. Translators are programs like any other, they contain faults. Until the 1990s, the idea of proving the correctness of a translator for a commercially used language was not taken seriously. The complexity of a translator and the volume of source it contained meant that the resources required would be uneconomical. Proofs that were created applied to toy languages, or languages that were so heavily subtyped as to be unusable in commercial applications.

Having translators generate correct machine code continues to be very important. Processors continue to become more powerful and support gigabytes of main storage. Researchers continue to increase the size of the language subsets for which translators have been proved correct,[849, 1020, 1530] They have also looked at proving some of the components of an existing translator, gcc, correct.[1019]

### Coding Guidelines

The phrase *the program is correct* is used by developers in a number of different contexts, for instance, to designate intended program behavior, or a program that does not contain faults. When describing adherence to the requirements of the C Standard, the appropriate term to use is *conformance*.

Adhering to coding guidelines does not guarantee that a program is correct. The phrase *correct program* does not really belong in a coding guidelines document. These coding guidelines are silent on the issue of what constitutes correct data.

The implementation shall not successfully translate a preprocessing translation unit containing a **#error** 89 preprocessing directive unless it is part of a group skipped by conditional inclusion.

#### Commentary

The intent is to provide a mechanism to unconditionally cause translation to fail. Prior to this explicit requirement, it was not guaranteed that a **#error**¹⁹³ directive would cause translation to fail, if encountered, although in most cases it did.
