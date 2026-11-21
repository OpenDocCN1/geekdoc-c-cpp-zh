
The absence of language features to simplify parallel for-loops iteration will frustrate some with a traditional computing background. Parallel Java has the most concise way to do this. On the other hand, this investigation focused very narrowly on for-loop-based numerical computation. The reader may decide that one of the other methods is more appropriate for other types of concurrency.

There is a key lesson here. Given that there are a variety of concurrency techniques available to the Java developer, the developer should instrument their application and compare the parallelized and unparallelized versions of their application to ensure they are obtaining the expected behavior.

This page intentionally left blank.

## 4 Java Invoking Native Code

When mixing Java and C, the designer would most likely use C for “number crunching” and to perform tasks that require low execution jitter. Java is likely to be used to perform other tasks such as logging, external application communications, inter-node coordination, and data persistence. Benchmarks were created to better understand how to most quickly invoke C from Java and to gauge the relative difficulties of the options. Here the focus is primarily on numerical data in arrays. This study does not attempt to investigate the use of structures or strings although most of alternatives investigated here support these.

Java provides a low-level API to make calls from Java to C and vice-versa. This is the Java Native Interface (JNI). Using JNI directly can be cumbersome because it can take multiple JNI service invocations to access array arguments. Integer arguments are passed directly, however.

If one starts with a C API, the method signatures would have to be modified to accept calls directly from Java. It is usually easier to write a proxy that accepts the Java calls, locks any Java arrays (so the garbage collector does not move the data), copies the arrays if needed, and then invokes the actual C function. When the C function returns, modified arrays have to be written back and unlocked.

This is the fastest way to access Java data, though it is awkward. The JNI proxy code is C code that must be compiled and linked for the target machine and operating system. Thus callouts via JNI are not platform independent.

There are higher level options for Java-to-C invocation. Most have a platform dependence, though one achieves platform independence for a significant set of popular operating systems and target hardware.

The higher level options typically hide the JNI details and seek to provide both a simple Java interface and a simple C interface. They typically build a native proxy class statically, as a developer compile-time action, or dynamically by building “glue” on-the-fly. Four such options are Java Native Access (JNA), BridJ, Simplified Wrapper and Interface Generator (SWIG), and HawtJNI.

From the description at the JNA repository site:

> “JNA provides Java programs easy access to native shared libraries (DLLs on Windows) without writing anything but Java code—no JNI or native code is required. [...] Access is dynamic at run time without code generation. [...] The Java call looks just like it does in native code. [...] The JNA library uses a small native library stub to dynamically invoke native code. The developer uses a Java interface to describe functions and structures in the target native library. [...] While some attention is paid to performance, correctness and ease of use take priority.”

Bridj is a library that:

35 “Java Native Interface Specification.” Oracle Java SE Documentation. <http://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/jniTOC.html> 36 “Java Native Access (JNA).” <https://github.com/twall/jna#readme> 37 “Bridj: Let Java & Scala Call C, C++, Objective-C, C#...” <http://code.google.com/p/bridj/>

> "Lets you call C, C++ and Objective-C libraries from Java as if you were writing native code. It is a recent alternative to JNA. With the help of [the tool] JNAeractor³⁸, it provides clean and unambiguous mappings to C/C++ code and a very straightforward and highly typed API to manipulate pointers, classes, structs, unions...."

With JNAeractor, a Java .jar file can be generated that has all the necessary glue logic prebuilt and can include the native library inside for great ease of use. With Bridj, Java code can be used to allocate structures in native memory, eliminating the need to convert Java data into C data with the associated overhead. Also, Bridj creates proxy Java objects that will clean up the C-side data when the Java objects are reclaimed. Thus, Bridj allows the developer to leverage the Java garbage collector to keep C data properly garbage collected as well. The code that JNAeractor generates is pure-Java, which means that the resulting Java proxy classes will run on any target machine and operating system that Bridj already runs on.

### SWIG³⁰:

> "Is a software development tool that connects programs written in C and C++ with a variety of high-level programming languages. SWIG is used with different types of target languages including common scripting languages such as Perl, PHP, Python, Tcl and Ruby [ and Java ] ... SWIG is typically used to parse C/C++ interfaces and generate the 'glue code' required for the above target languages to call into the C/C++ code."

To generate this glue code requires that the developer write a SWIG-specific interface file that identifies a variety of structure mapping options and identifies the API that is to be exposed. SWIG generates proxy Java and C code. The C code must be compiled and linked for the target machine and operating system.

### Finally, HawtJNI⁴⁰:

> "HawtJNI is a code generator that produces the JNI code needed to implement Java native methods. It is based on the jnigen code generator that is part of the SWT Tools project which is used to generate all the JNI code which powers the eclipse platform."

HawtJNI lets the developer write a Java source class with methods that match the target C methods and it generates the required JNI code proxy. For those that like Maven¹, it is well integrated into Maven.

## 4.1 Generating Bridge Code for Java to C Invocation

Each of the bridging tools/libraries has its own way to create the bridge code to C. For the experiments performed here, the targeted C code is shown in Listing 4-1 and Listing 4-2. The code is shown in two listings for clarity.

### Listing 4-1. C Test Methods with Integer Arguments

```
int sfInt1 (int i1){
    return i1;
}

int sfInt2 (int i1, int i2){
    return i1;
}

int sfInt5 (int i1, int i2, int i3, int i4, int i5){
    return i1;
}

int sfInt10 (int i1, int i2, int i3, int i4, int i5, int i6, int i7, int i8, int i9, int i10){
    return i1;
}
```

### Listing 4-2. C Test Methods with Array Arguments

```
// Access one value from the array
double saDouble1(const double a1[]){
    return a1[0];
}

// Access one value from one array. Ignore the second array
double saDouble2 (const double a1[], const double a2[], int n){
    return a1[0];
}

// Modify the contents of the second array, by copying from the first array
double saDouble2rw (const double a1[], double a2[], int n){
    for (i = 0; i<n; i++){
        a2[i] = a1[i];
    }
    return a1[0];
}
```

### 4.1.1 Java Native Interface

The JNI API and specification42 are part of the documentation for the Java Standard Edition. To use JNI directly the developer has to either:

- rewrite the targeted method signatures following JNI conventions, or
- write a proxy class in C that follows the JNI conventions and calls the desired C API.

Then this C code is compiled, linked, and distributed as a platform-specific native library.

The JNI code for the tests performed here is shown in Listing 4-3 and Listing 4-4. JNI adds two arguments to all method calls, for the JNIEnv and the jclass arguments. These allow the C code to make callbacks into Java to access metadata and data from the Java side.

42 "Java Native Interface Specification." Oracle Java SE Documentation, <http://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/jniTOC.html>
