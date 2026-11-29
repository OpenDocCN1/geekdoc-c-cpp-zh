The implementation provides unique mappings for sequences consisting of one or more nondigits (2.10) followed by a period (.) and a single nondigit.

# Other Languages

Other languages either specified to operate within the same operating systems and file systems limitations as C and such have to deal with the same issues, or require an integrated development environment to be created before they can be used.

# Common Implementations

Implementations invariably pass the sequence of characters that appear between the delimiters (when searching other places a directory path may be added) as an argument in a call to fopen or equivalent system function. The called library function will eventually call some host operating system function that interfaces to the host file system. The C translator's behavior is thus controlled by the characteristics of the host file system and how it maps character sequences to file names. The handling of the period character varies between file systems, known behaviors include:

+   - Unix based file systems permit more than one period in a file name.
+   - MS-DOS based file systems only permit a single period in a file name.
+   - RISCOS, an operating system for the Acorn ARM processor does not support filenames that contain a period. For this host file names, that contained a period, specified in a #include directive were mapped using a directory structure. All file names ending in the characters .h were searched for in a directory called h.

# Coding Guidelines

Because an implementation is not required to provide a unique mapping for all sequences it is possible that an unintended header or source file will be accessed, or the translator will fail to identify a known header or source file. The possible consequences of an unintended access are discussed elsewhere, while failure to identify known header or source file will cause a diagnostic to be issued. The cost/benefit issues associated with using character sequences having a unique mapping in the different environments that the source may be translated in is outside the scope of these coding guidelines.

![](bbox=[0.02, 0.52, 0.08, 0.58])

The first character shall be a letter not a digit.

# Commentary

This requirement only applies to the first character of the sequence that implementations are required to provide a unique mapping for. The wording was changed for the response to DR #302.

# C90

The requirement that the first character not be a digit is new in C99. Given that it is more restrictive than that required for existing C90 implementations (and thus existing code) it is unlikely that existing code will be affected by this requirement.

# C++

This requirement is new in C99 and is not specified in the C++ Standard (the argument given in the C90 subsection (above) also applies to C++).

# Common Implementations

Most implementations support a first character that is not a letter.

The implementation may ignore the distinctions of alphabetical case and restrict the mapping to eight significant characters before the period.