directory that includes the file containing the directive. In case that it is not there, the compiler searches the file in the default directories where it is configured to look for the standard header files. If the file name is enclosed between angle-brackets <> the file is searched directly where the compiler is configured to look for the standard header files. Therefore, standard header files are usually included in angle-brackets, while other specific header files are included using quotes.

# Pragma directive (#pragma)

This directive is used to specify diverse options to the compiler. These options are specific for the platform and the compiler you use. Consult the manual or the reference of your compiler for more information on the possible parameters that you can define with #pragma.

If the compiler does not support a specific argument for #pragma, it is ignored - no error is generated.

# Predefined macro names

The following macro names are defined at any time:

macrovalue

__LINE__ Integer value representing the current line in the source code file being compiled.

__FILE__ A string literal containing the presumed name of the source file being compiled.

__DATE__ A string literal in the form “Mmm dd yyyy” containing the date in which the compilation process began.

__TIME__ A string literal in the form “hh:mm:ss” containing the time at which the compilation process began.

An integer value. All C++ compilers have this constant defined to some value. If the compiler is fully __cplusplus compliant with the C++ standard its value is equal or greater than 199711L depending on the version of the standard they comply.

For example: