# Initialization:

+   cmake_minimum_required. Set the minimum required version of Cmake for a project.

+   cmake_policy. Manage CMake policy settings. (This is used to select between old and new behaviors in CMake.)

+   project. Set a name, version, and enable languages for the entire project. (If no languages specified, defaults to C and C++.)

+   option. Provide an option that the user can (optionally) select.

# Adding targets:

+   add_executable. Add a program target.

+   add_library. Add a library target.

+   add_test. Add a test target. (This is used in conjunction with the module CTest.)

+   add_custom_target. Add a target with no output file that is always out of date.

+   add_custom_command. Add a custom build rule to the generated build system.