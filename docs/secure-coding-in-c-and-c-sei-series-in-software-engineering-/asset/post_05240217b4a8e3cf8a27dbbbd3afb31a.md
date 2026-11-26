
boundary (output sanitization). Data sanitization and input validation may coexist and complement each other.

The problem with the exploitable `system()` function call, described at the start of this section, is the context of the call. The `system()` command has no way of knowing that this request is invalid. Because the calling process understands the context in this case, it is the responsibility of the calling process to sanitize the data (the command string) before invoking a function in a different logical unit (a system library) that does not understand the context. This is best handled through data sanitization.

### Validation

Validation is the process of ensuring that input data falls within the expected domain of valid program input. For example, method arguments not only must conform to the type and numeric range requirements of a method or subsystem but also must contain data that conforms to the required input invariants for that method or subsystem.

### Boundaries and Interfaces

It is important that all boundaries and interfaces be considered. For example, consider the simple application architecture shown in Figure 9.8. It is important to sanitize data being passed across all system interfaces. Examining and validating data exchanged in this fashion can also be useful in identifying and preventing probing, snooping, and spoofing attacks.

![](img/306ff08bf9633cc820247ee762b7c9da_302_0.png)

Figure 9.8. Exploitable interfaces (Source: [Wallnau 2002])

Whitelisting and blacklisting are two approaches to data sanitization. Blacklisting attempts to exclude inputs that are invalid, whereas whitelisting requires that only valid inputs are accepted. Whitelisting is generally recommended because it is not always possible to identify all invalid values and because whitelisting fails safe on unexpected inputs.

### Blacklisting

One approach to data sanitization is to replace dangerous characters in input strings with underscores or other harmless characters. Example 9.1 contains some sample code that performs this function. Dangerous characters are characters that might have some unintended or unanticipated results in a particular context. Often these characters are dangerous because they instruct an invoked subsystem to perform an operation that can be used to violate a security policy. We have already seen, for example, how a "," character can be dangerous in the context of a system() call or other command that invokes a shell because it allows the user to concatenate additional commands onto the end of a string. There are other characters that are dangerous in the context of an SQL database query or URL for similar reasons.

### Example 9.1. Blacklisting Approach to Data Sanitization

Click here to view code image

```
01 int main(int argc, char *argv[]) {
02    static char bad_chars[] = " ;|&<>`";
03    char * user_data;
04
05    char * cp; /* cursor into example string */
06
07    user_data = getenv("QUERY_STRING");
08    for (cp = user_data; *(cp += strcspn(cp, bad_chars)); )
09       *cp = '_';
10    exit(0);
11 }
```

The problem with this approach is that it requires the programmer to identify all dangerous characters and character combinations. This may be difficult or impossible without having a detailed understanding of the program, process, library, or component being called. Additionally, depending on the program environment, there could be many ways of encoding or escaping input that may be interpreted with malicious effect after successfully bypassing blacklist checking.

### Whitelisting

A better approach to data sanitization is to define a list of acceptable characters and remove any character that is not acceptable. The list of valid input values is typically a predictable, well-defined set of manageable size. For example, consider the `tcp_wrappers` package written by Wietse Venema and shown in Example 9.2.

The benefit of whitelisting is that a programmer can be certain that a string contains only characters that he or she considers to be safe.

Whitelisting is recommended over blacklisting because, instead of having to trap all unacceptable characters, the programmer only needs to ensure that acceptable characters are identified. As a result, the programmer can be less concerned about which characters an attacker may try in an attempt to bypass security checks.

### Example 9.2. tcp_wrappers Package Written by Wietse Venema

Click here to view code image

```
01 int main(void) {
02   static char ok_chars[] = "abcdefghijklmnopqrstuvwxyz\
03   ABCDEFGHIJKLMNOPQRSTUVWXYZ\
04   1234567890-._@";
05
06   char *user_data; /* ptr to the environment string */
07   char *cp; /* cursor into example string */
08
09   user_data = getenv("QUERY_STRING");
10   printf("%s\n", user_data);
11   for (cp = user_data; *(cp += strspn(cp, ok_chars)); )
12      *cp = ' ';
13   printf("%s\n", user_data);
14   exit(0);
15 }
```

### Testing

After you have implemented your data sanitization and input validation functions, it is important to test them to make sure they do not permit dangerous values. The set of illegal values depends on the context. A few examples of illegal values for strings that may be passed to a shell or used in a file name are the null string, "..", "...", strings starting with "/" or ".", any string containing "~/" or "~", control characters, and any characters with the most significant bit set (especially decimal values 254 and 255). Again, your code should not be checking for dangerous values, but you should test to ensure that your input validation functions limit input values to safe values.

## 9.5. Implementation

### Compiler Security Features

C and C++ compilers are generally lax in their type-checking support, but you can generally increase their level of checking so that some mistakes can be detected automatically. Turn on as many compiler warnings as you can and change the code to cleanly compile with them, and strictly use ANSI prototypes in separate header (.h) files to ensure that all function calls use the correct types.

For C or C++ compilations using GCC, use at least the following as compilation flags (which turn on a host of warning messages) and try to eliminate all warnings:

```
gcc -Wall -Wpointer-arith -Wstrict-prototypes -O2
```

The -O2 flag is used because some warnings can be detected only by the data flow analysis performed at higher optimization levels. You might want to use -W -pedantic as well or more specialized flags such as -Wstrict-overflow=3 to diagnose algebraic simplification that may lead to bounds-checking errors.

For developers using Visual C++, the /GS option should be used to enable canaries and to perform some stack reorganization to prevent common exploits. This stack reorganization has evolved over time. Figure 9.9 shows the evolution of the /GS flag for Visual C++. The /GS option was further enhanced in Visual Studio 11 [Burrtel 2012]. In reviewing stack-based corruption cases that were not covered by the existing /GS mechanism, Microsoft noted that misplaced null terminators were a common problem. In the following program fragment, for example, the ManipulateString() function correctly writes data within the bounds of the string buf but fails to keep track of the final length cch of the resulting string:

### 2002 Version of /GS

| Buffers | Automatic variables | Canary | EBP | EIP | Arguments |
|---|---|---|---|---|---|

### 2003 Windows server

| Automatic variables | Buffers | Canary | EBP | EIP | Arguments |
|---|---|---|---|---|---|

### 2005

| Function pointers | Automatic variables | Buffers | Canary | EBP | EIP | Args |
|---|---|---|---|---|---|---|

Figure 9.9. /GS flag for Visual C++

Click here to view code image

```
01 char buf[MAX];
02 int cch;
03 ManipulateString(buf, &cch);
04 buf[cch] = '\0';
```

The instruction that null-terminates the string could consequently write outside the bounds of the string buffer without corrupting the cookie installed by the /GS option. To address this problem, Visual Studio inserts range validation instructions on line 3 of the following code generated assembly code to guard against an out-of-bounds write to memory:

Click here to view code image

```
01 move eax, DWORD PTR _cch$[ebp]
02 mov DWORD PTR $T1[ebp], eax
03 cmp DWORD PTR $T1[ebp], 20 ; 0000014H
04 jae SHORT $LN3@main
05 jmp SHORT $LMAIN@main
06 $LN3@main:
07 call __report_rangecheckfailure
08 $LN4@main:
09 mov ecx, DWORD PTR $T1[ebp]
10 mov BYTE PTR buf$[ebp+ecx], 0
```

Roughly speaking, the compiler has inserted code equivalent to lines 4 to 7 in the following code fragment before null-terminating the string:

Click here to view code image

```
01 char buf[MAX];
02 int cch;
03 ManipulateString(buf, &cch);
04 if ((unsigned int) cch >= MAX) {
05 __report_rangecheckfailure();
06 }
07 buf[cch] = '\0';
```

The SDL includes a number of recommendations beyond the scope of /GS where the compiler is able to assist secure software development. These range from specific code generation features such as using strict_gs_check to security-related compiler warnings and more general recommendations to initialize or sanitize pointers appropriately [Burrell 2011]. Visual Studio 2012 adds a new /sdl switch, which provides a single mechanism for enabling such additional security support. The /sdl switch causes SDL mandatory compiler warnings to be treated as errors during compilation and also enables additional code generation features such as increasing the scope of stack buffer overrun protection and initialization or sanitization of pointers in a limited set of well-defined scenarios. The /sdl compiler switch is disabled by default but can be enabled by
