local type inference in variable declarations or whether the type must
be explicitly stated.

> NOTE
> 
> All of these compile options can be controlled at either the Project
> or File level. File-level compiler options override Project-level
> options.

The Compile pane also defines a number of different compiler options
that can be adjusted to improve the reliability of your code. For
example, unused variables may only warrant a warning, whereas a
path that doesn't return a value is more serious and should generate a
build error. It is possible to either disable all these warnings or treat all
of them as errors.

Visual Basic developers also have the ability to generate XML
documentation. Of course, because the documentation takes time to
generate, it is recommended that you disable this option for debug
builds. This can speed up the debugging cycle; however, when the
option is turned off, warnings are not given for missing XML
documentation.

The last element of the Compile pane is the Build Events button. Click
this button to view commands that can be executed prior to and after
the button. Because not all builds are successful, the execution of the
post-build event can depend on a successful build. C# projects have a
separate Build Events tab in the project properties pages for
configuring pre- and post-build events.

# Build (C# and F# Only)

The Build tab, as shown in Figure 6-11, is the C# equivalent of the
Visual Basic Compile tab. This tab enables the developer to specify the
project's build configuration settings. For example, the Optimize code
setting can be enabled, which results in assemblies that are smaller,
faster, and more efficient. However, these optimizations typically
increase the build time, and as such are not recommended for the
Debug build.