# Setting Up Function Pointers to OpenGL Routines

Function pointers to OpenGL routines allow you to deploy your application across multiple versions of Mac OS X regardless of whether the entry point is supported at link time or runtime. This practice also provides support for code that needs to run cross-platform—in both Mac OS X and Windows.

Note: If you are deploying your application only in Mac OS X v10.4 or later, you do not need to read this chapter. Instead, consider the alternative, which is to set the gcc attribute that allows weak linking of symbols. Keep in mind, however, that weak linking may impact your application’s performance. For more information, see “Frameworks and Weak Linking”.

This appendix discusses the tasks needed to set up and use function pointers as entry points to OpenGL routines:

+   - “Obtaining a Function Pointer to an Arbitrary OpenGL Entry Point” (page 155) shows how to write a generic routine that you can reuse for any OpenGL application on the Macintosh platform.
+   - “Initializing Entry Points” (page 156) describes how to declare function pointer type definitions and initialize them with the appropriate OpenGL command entry points for your application.

# Obtaining a Function Pointer to an Arbitrary OpenGL Entry Point

Getting a pointer to an OpenGL entry point function is fairly straightforward from Cocoa. You can use the Dynamic Loader function NSLookupAndBindSymbol to get the address of an OpenGL entry point.

Keep in mind that getting a valid function pointer means that the entry point is exported by the OpenGL framework; it does not guarantee that a particular routine is supported and valid to call from within your application. You still need to check for OpenGL functionality on a per-renderer basis as described in “Detecting Functionality” (page 73).

Listing C-1 shows how to use NSLookupAndBindSymbol from within the function MyNSGLGetProcAddress. When provided a symbol name, this application-defined function returns the appropriate function pointer from the global symbol table. A detailed explanation for each numbered line of code appears following the listing.

# Listing C-1 Using NSLookupAndBindSymbol to obtain a symbol for a symbol name

```
#import <mach-o/dyld.h>
#import <stdint.h>
#import <string.h>

void * MyNSGLGetProcAddress (const char *name)
{
    NSSymbol symbol;
    char *symbolName;
```