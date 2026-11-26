```
08  setjmp(buf);
09
10  g(n);
11  }
12
13  void g(int n) {
14      h(n);
15  }
16
17  void h(int n) {
18      longjmp(buf, 2);
19  }
```

Example 3.14 shows the implementation of the jmp_buf data structure and related definitions on Linux. The jmp_buf structure (lines 11–15) contains three fields. The calling environment is stored in __jmpbuf (declared on line 1). The jmp_buf type is an integer array containing six elements. The #define statements indicate which values are stored in each array element. For example, the base pointer (BP) is stored in __jmp_buf[3], and the program counter (PC) is stored in __jmp_buf[5].

# Example 3.14. Linux Implementation of jmp_buf Structure

Click here to view code image

```
01  typedef int __jmp_buf[6];
02
03  #define JB_BX 0
04  #define JB_SI 1
05  #define JB_DI 2
06  #define JB_BP 3
07  #define JB_SP 4
08  #define JB_PC 5
09
10  define JB_SIZE 24
11
12  typedef struct __jmp_buf_tag {
13      __jmp_buf __jmpbuf;
14      int mask_was_saved;
15      __sigset_t __saved_mask;
16  } jmp_buf[1];
```

Example 3.15 shows the assembly instructions generated for the longjmp() command on Linux. The movl instruction on line 2 restores the BP, and the movl instruction on line 3 restores the stack pointer (SP). Line 4 transfers control to the stored PC.

# Example 3.15. Assembly Instructions Generated for longjmp() on Linux

Click here to view code image

```
longjmp(env, i)
1  movl i, %eax /* return i */
2  movl env, __jmpbuf[JB_BP], %ebp
3  movl env, __jmpbuf[JB_SP], %esp
4  jmp (env, __jmpbuf[JB_PC])
```

The longjmp() function can be exploited by overwriting the value of the PC in the jmp_buf buffer with the start of the shellcode. This can be accomplished with an arbitrary memory write or by a buffer overflow directly into a jmp_buf structure.

# 3.10. Exception Handling

An exception is any event that is outside the normal operations of a procedure. For example, dividing by zero will generate an exception. Many programmers implement exception handler blocks to handle these special cases and avoid unexpected program termination. Additionally, exception handlers are chained and called in a defined order until one can handle the exception.

Microsoft Windows supports the following three types of exception handlers. The operating system calls them in the order given until one is successful.

+   1. Vectored exception handling (VEH). These handlers are called first to override a structured exception handler. These exception handlers were added in Windows XP.

+   2. Structured exception handling (SEH). These handlers are implemented as per-function or per-thread exception handlers.