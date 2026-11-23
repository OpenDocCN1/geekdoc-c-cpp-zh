# set LD_LIBRARY_PATH.

```
#!/bin/bash
export LD_LIBRARY_PATH=$ORIGIN/my_libs/
./my_program
```

+   3. Or set the -rpath flag to the linker, ld, with the relative path to your libraries. If you are not invoking the linker directly, you can send linker commands through GCC with -Wl.

```
gcc -o my_program main.c -lmylib -Lmy_libs/ -Wl,-rpath,$ORIGIN/my_libs/
```

The relative path to your library comes after -rpath, following the comma.

```
anton:~/projects/wto_guides_pvt/book_testing/06_dynamic_lib/master$ ldd my_program
	linux-vdso.so.1 (0x00007ffe76c86000)
	libsecond.so => not found
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f08e8a7a000)
	/lib64/ld-linux-x86-64.so.2 (0x80007feeb87a000)
```

Figure 12.5. After building the program finds libsecond.so in a local directory.

+   4. Have your program open the library in code using dlopen(), then look for functions and hook them up to function pointers using dlsym().

With one of these methods you should then be able to create an archive of your binary, your assets folder, and your lib/ folder, and distribute it.