Note : I leave this as homework to reader's compile, a DLL obfuscate it using "Dotfuscator Community Edition" which comes with Visual Studio.NET and try viewing the same using ILDASM.

# (I) What is the difference between Convert.toString and .toString() method?

Just to get an understanding of what the above question means see the below code.

```
int i =0;
MessageBox.Show(i.ToString());
MessageBox.Show(Convert.ToString(i));
```

We can convert the integer "i" using "i.ToString()" or "Convert.ToString" so what's the difference. The basic difference between them is "Convert" function handles NULLs while "i.ToString()" does not it will throw a NULL reference exception error. So as good coding practice using "convert" is always safe.

# (A) What is Native Image Generator (Ngen.exe)?

The Native Image Generator utility (Ngen.exe) allows you to run the JIT compiler on your assembly's MSIL and generate native machine code which is cached to disk. After the image is created .NET runtime will use the image to run code rather than from the hard disk. Running Ngen.exe on an assembly potentially allows the assembly to load and execute faster, because it restores code and data structures from the native image cache rather than generating them dynamically.

Below are some points to be remembered for Native Image Generator :

+   ✓ Native images load faster than MSIL because JIT compilation and type-safety verification is eliminated.
+   ✓ If you are sharing code between process Ngen.exe improves the performance significantly: As Native image generated Windows PE file so a single DLL file can be shared across applications. By contrast JIT produced code are private to an assembly and can not be shared.
+   ✓ Native images enable code sharing between processes.
+   ✓ Native images require more storage space and more time to generate.
+   ✓ Startup time performance improves lot. We can get considerable gains when applications share component assemblies because after the first application has been started the shared components are already loaded for subsequent applications. If assemblies in an application must be loaded from the hard disk, does not benefit as much from native images because the hard disk access time shadows everything.
+   ✓ Assemblies in GAC do not benefit from Native image generator as the loader performs extra validation on the strong named assemblies thus shadowing the benefits of Native Image Generator.
+   ✓ If any of the assemblies change then Native image should also be updated.
+   ✓ You should have administrative privilege for running Ngen.exe.