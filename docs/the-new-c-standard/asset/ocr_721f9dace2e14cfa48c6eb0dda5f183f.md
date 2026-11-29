# Commentary

The C Standard cannot require that the environment in which a translator executes be capable of knowing the current date. However, it can require that a value always be supplied by the translator.

# Common Implementations

The time library function, assuming this is how the translator obtains the current date, returns the value (time_t)-1 if the current calendar time is not available.

# 2007 __FILE__ The presumed name of the current source file (a character string literal).

# Commentary

It is only the presumed name because the value may have previously been changed, earlier in the source file being translated, using a #line directive, or may have to be guessed (e.g., if the source was read from stdin standard input).

# Other Languages

Perl supports both the special variable $PROGRAM_NAME and the global special constant __FILE__.

# 2008 __LINE__ The presumed line number (within the current source file) of the current source line (an integer constant).

# Commentary

It is only the presumed name because the value may have previously been changed, earlier in the source file being translated, using a #line directive.

# Other Languages

Perl supports the global special constant __LINE__.

# 2009 __STDC__ The integer constant 1, intended to indicate a conforming implementation.

# Commentary

The macro __STDC__ allows for conditional translation on whether the translator claims to be standard-conforming. It is defined as having the value 1. Future versions of the Standard could define it as 2, 3, etc., to allow for conditional compilation on which version of the Standard a translator conforms to. The C89 Committee felt that this macro would be of use in moving to a conforming implementation.

# C++

Whether __STDC__ is predefined and if so, what its value is, are implementation-defined.

It is to be expected that a C++ translator will not define the __STDC__ the two languages are different, although a conforming C++ translator may often behave in a fashion expected of a conforming C translator. Some C++ translators have a switch that causes them to operate in a C compatibility mode (in this case it is to be expected that this macro will be defined as per the requirements of the C Standard).

# Common Implementations

Some implementations define this macro to have the value 0 when operating in non-standard's conforming mode and sometimes the value 2 when extensions to the standard are enabled.