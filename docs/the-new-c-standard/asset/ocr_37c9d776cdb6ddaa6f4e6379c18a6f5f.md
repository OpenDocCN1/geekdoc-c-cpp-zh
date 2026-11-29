# C++

The C++ Standard does not specify any intent behind its support for this functionality.

# Common Implementations

If the program was invoked from the command line, the arguments are usually the sequence of characters appearing after the name of the program on the line containing the program image name. The order of the strings appearing in successive elements of the argv array is the same order as they appeared on the command line and the space character is treated as the delimiter.

In GUI environments more information is likely to be contained in configuration files associated with the program to be executed. Many GUIs implement click, or drag-and-drop, by invoking a program with argv[1] denoting the name of the clicked, or dropped-on, file and argv[2] denoting the name of the dropped file, or some similar convention.

# Coding Guidelines

Making use of argv necessarily relies on implementation-defined behavior. Where the information is obtained, and the ordering of strings in argv, are just some of the issues that need to be considered.

+   173 If the host environment is not capable of supplying strings with letters in both uppercase and lowercase, the implementation shall ensure that the strings are received in lowercase.

+   argv lowercase

# Commentary

This choice reflects C’s origins in Unix environments. Some older host environments convert, by default, all command line character input into a single case. A commonly occurring program argument is the name of a file. Unix filenames tend to be in lowercase and the file system is case-sensitive. Having an application accept non-filename arguments in lowercase has a lower cost than insisting that filenames be in uppercase.

# C++

The C++ Standard is silent on this issue.

# Common Implementations

In some mainframe environments, the convention is often to use uppercase letters. Although entering lowercase letters is difficult, it has usually proven possible to implement.

# Coding Guidelines

Most modern hosts support the use of both upper- and lowercase characters. The extent to which a program needs to take account of those cases where they might not both be available will depend on the information passed via argv and the likelihood that the program will need to be ported to such a host.

+   174 — If the value of argc is greater than zero, the string pointed to by argv[0] represents the program name; the

+   argv program name

# Commentary

What is the program name? It is usually thought of as the sequence of characters used to invoke the program, which in turn relates in some way to the program image (perhaps the name of a file).

# Common Implementations

Under MS-DOS typing, abc on the command line causes the program abc.exe to be executed. In most implementations, the value of argv[0] in this case is abc.exe even though the extension .exe may not have appeared on the command line.

Unix based environments use the character sequence typed on the command line as the name of the program. This does not usually include the search path along which the program was found. For symbolic links the name of the symbolic link is usually used, not the name of the file linked to.

# Coding Guidelines

Some programs use the name under which they were invoked to modify their behavior, for instance, the GNU file compression program is called gzip. Running the same program, having renamed it to gunzip,