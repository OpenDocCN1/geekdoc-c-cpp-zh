If you move a library into a local folder you can use otool -D ./mylib.dylib to check its internal ID. This should also be a path relative to the executable that links against it. You can change the ID with install_name_tool -id.

```
install_name_tool -id @executable_path/libs/libmylibrary.dylib \
libs/libmylibrary.dylib
```

+   1. The first argument is the path to the library, relative to the program.
+   2. The second argument is the library file to modify.

These two commands should allow you to bundle your library in a directory with the binary and run your program from another working directory. See the man page for install_name_tool for more options.

# App Bundles

MacOS and iOS applications are commonly redistributed in an application bundle. This is just a directory with a standardised structure, and the .app filename extension. All of the assets, the binary, and your bundled .dylib shared objects sit within the bundle, but it appears to be a single executable program to the user. You can have Xcode create the app bundle for you, or you can manually create it. There is sufficient documentation for creating the structure on the Apple website under Bundle Structures on developer.apple.com.

If you create your own bundle, you will need to use install_name_tool, as in the previous section because it will always be launched from an external working directory. You can write a script to create the bundle, copy files into the directory structure, and invoke install_name_tool on the program binary and any libraries as part of your build process.