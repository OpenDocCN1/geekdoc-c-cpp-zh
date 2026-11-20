# Setting properties for all targets:

+   - `add_compile_options`. Adds options to the compilation of source files in the current directory and below. (This command should precede an `add_executable` or `add_library` command.)
+   - `add_definitions`. Adds -D define flags to the compilation of source files in the current directory and below.
+   - `include_directories`. Add directories to the list of include directories used for compiling programs.
+   - `link_libraries`. Add libraries to the list of libraries used for linking programs. (This command appends to the list, each time it is invoked.)
+   - `link_directories`. Specify directories in which the linker is to look for libraries.

# Processing other files or directories:

+   - `add_subdirectory`. Add a subdirectory to the build.
+   - `include`. Load and run CMake code from a file or module.