# Manually Constructing a ROP Payload

One of the main obstacles to writing ROP payloads is the amount of time needed to find just the right instruction sequence to meet your needs. At a very simple level, because ARM instructions are either two or four bytes aligned, you can just use a simple disassembler and the grep utility for finding them. This can be enough when it comes to simple payloads, because you generally need only a handful of instruction sequences. In this section, you explore this process to get a better feeling of the mental steps that you have to follow to build such a payload.

On the iPhone, all the system libraries are stored together inside a huge “cache” called dyld_shared_cache. To start looking for instructions you need to find a way to extract a library from the shared cache. To do that, you use a tool called dyld_decache, which you can find at https://github.com/kennytm/Miscellaneous. Here you see how to export libSystem on Mac OS X with the decrypted file system mounted (relative path):

```
./dyld_decache -f libSystem
System/Library/Caches/com.apple.dyld/dyld_shared_cache_armv7
```

The other important parts of the address space where an attacker can find suitable gadgets are the dynamic linker and the main binary of the application. The former, called dyld, is located at /usr/lib/dyld. The latter is typically inside the application bundle.

To write a ROP payload you start by performing a simple operation, such as writing a word to an already open socket using ROP. The following C code is what you are trying to emulate using ROP:

```
char str[] = "TEST";
write(sock, str, 4);
close(sock);
```

When you compile this code, you obtain the following ARM assembly code snippet:

```
__text:0000307C LDR.W R0, [R7,#0x84+sock] ; int
__text:00003080 LDR.W R1, [R7,#0x84+testString] ;
void *
__text:00003084 LDR.W R2, [R7,#0x84+var_BC] ; size_t
__text:00003088 BLX _write
__text:0000308C STR.W R0, [R7,#0x84+var_F4]
__text:00003090 LDR.W R0, [R7,#0x84+sock] ; int
__text:00003094 BLX _close
```

As expected, the payload is pretty trivial; the compiler uses the stack to store the return value of write() and it reads all the necessary parameters from the stack.