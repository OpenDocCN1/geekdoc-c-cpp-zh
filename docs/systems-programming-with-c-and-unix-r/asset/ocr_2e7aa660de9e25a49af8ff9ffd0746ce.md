```
main:     pushl   %ebp
          movl    %esp, %ebp
          subl    $24, %esp
          andl    $-16, %esp
          movl    $0, %eax
          addl    $15, %eax
          addl    $15, %eax
          shrl    $4, %eax
          sall    $4, %eax
          subl    %eax, %esp
          [...]
```

The assembly code is the set of instructions that will be executed on the processor. For example, movl and subl are processor-level instructions. The exact assembly listing produced by compiling will depend upon the particular processor for which the program is compiled.

The third and final step in the compilation process is called assembling. During this step, assembly code is translated into machine code to get it ready to run. Assembly code is a human-readable version of machine code, much like ASCII symbols are a human-readable version of byte values. (Imagine trying to read text looking at the raw byte values.) Each machine code instruction is actually a set of byte values telling the processor what to do. The assembly instruction is a human-readable translation of those byte values.

As seen throughout this section, the gcc compiler has several options to control when to stop the build process. Table 6.1 summarizes these options. Most compilers have similar options, as well as options that affect how compilation is performed. One of the most important options is to include debugging information in the executable. This option was introduced in Section 1.2.3. For the gcc compiler, this option is given using the -g flag. A related option is to optimize

Table 6.1 The gcc compiler options for stopping the build process at various stages (assumes code.c as input and no other options).

| Stop after ... | gcc flag | Output produced |
| :--- | :--- | :--- |
| preprocessing | -E | modified source (streamed to stdout) |
| compiling | -S | assembly code (code.s) |
| assembling | -c | object code (code.o) |
| linking | [none] | executable (a.out) |