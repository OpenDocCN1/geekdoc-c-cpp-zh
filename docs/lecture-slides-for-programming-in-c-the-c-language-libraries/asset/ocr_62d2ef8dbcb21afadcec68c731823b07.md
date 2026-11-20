+   project: collection of source code to be built using CMake

+   target: something to be built by build process, such as executable or library

+   target typically associated with one or more source files

+   target has numerous properties (e.g., compiler flags and linker flags)

+   target names cannot contain whitespace

+   by default, following build configurations are supported:

| Name | Description |
| --- | --- |
| Debug | basic debugging code/information enabled |
| Release | basic optimization enabled |
| RelWithDebInfo | optimized build with debugging code/information enabled as well |
| MinSizeRel | smallest (but not necessarily fastest) code |