memory available to a translator, but it does provide flexibility. There are a few cases where limits may be imposed because an implementation has chosen to use fixed-size data structures.

One limit not mentioned in the standard is the maximum number of characters in a macro, during expansion. Several implementations have limits in this area, sometimes as low as 256. The limit for macro definitions is covered by the logical line length.

# ## Coding Guidelines

Exceeding any defined minimum limits is a calculated risk. Some of the limits may be hard to design around, for instance, the number of identifiers with external linkage. What is the cost, both in developer effort and loss of design integrity, of adapting a program to fit within these limits? What is the likelihood of encountering a translator that cannot process a source file that exceeds some limit? Is it worth paying the cost to be certain of having source that is translatable by such translators? While the environments where translators are resource-limited are becoming rare, many translators continue to contain some of their own, internal, fixed limits.

A translator may have other limits that are not described in the C Standard. These will have to be dealt with, by developers, as they are encountered.

275 the library-related limits are discussed in clause 7.

**C++**

Clause 18.2 contains an Implementation Limits:.

# ## 5.2.4.1 Translation limits

276 The implementation shall be able to translate and execute at least one program that contains at least one instance of every one of the following limits.13)

# ## Commentary

This is a requirement on the implementation (a single preprocessing translation unit containing all of the constructs given here, to the limits specified). The topic of a perverse implementation, one that can successfully translate a single program containing all of these limits but no other program, crops up from time to time. Although of theoretical interest, this discussion is of little practical interest, because writing a translator that only handled a single program would probably require more effort than writing one that handled programs in general.

The values for these limits were not obtained by measuring how often each construct appeared within existing source code. There is no claim that a program containing an instance of all such constructs is in any way representative of a typical program.

> > Some of the limits chosen represent interesting compromises. The goal was to allow reasonably large portable programs to be written, without placing excessive burdens on reasonably small implementations, some of which might run on machines with only 64 K of memory. In C99, the minimum amount of memory for the target machine was raised to 512 K. In addition, the Committee recognized that smaller machines rarely serve as a host for a C compiler: programs for embedded systems or small machines are almost always developed using a cross compiler running on a personal computer or workstation. This allows for a great increase in some of the translation limits.

A program containing an instance of all such limits is one of the tests included in the commercially available C validation suites that used to be used by NIST and BSI.

**C++**