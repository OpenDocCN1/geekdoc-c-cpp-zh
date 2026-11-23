# Tips and Common Problems

+   - Don't get carried away with complicated build systems! It's easy to spend far too much time maintaining these things, and that isn't productive coding.
+   - It's worth learning how to use and write simple Makefiles, and build from CMake files, because they are so commonly used.
+   - Using meta-build systems as your main build system will slow down your first-time builds on a machine considerably because they add additional build steps, such as searching for required libraries.
+   - Using a generated Makefile on subsequent builds will typically still build more slowly than your hand-written Makefile or build script.
+   - Generated build files can be very difficult to understand and hand-tweak.
+   - There are a huge variety of build system tools available for C and C++. There is a tool similar to Make, called Ninja, that is intended to work with meta-build systems. The Qt project has its own build systems; `qmake` and `Qbs`.
+   - If you use Visual Studio you can run all its build tools from the command line. They will be on the path if you run the Developer Command Prompt. You may then compile from the command line using `c1.exe`, in a very similar way to GCC and Clang. See Microsoft's online MSVC documentation for command line flags. This can be simpler than setting up project builds in the IDE menus.

```
c1 main.c
```

+   - Try to build new software doing full rebuilds of all your project files on every compile - keeping builds to a few seconds will train you to recognise problematic code. "I'm not slacking off, my code is compiling!" is probably a good indication that your build or implementation complexity is far too high, which is impacting your build productivity (and the environment and the