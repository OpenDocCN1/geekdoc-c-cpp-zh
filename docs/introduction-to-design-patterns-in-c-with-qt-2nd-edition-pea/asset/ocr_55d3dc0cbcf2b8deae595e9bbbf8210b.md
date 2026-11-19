The media player examples and exercises have been rewritten to use Phonon.1 The FileVisitor example, which was originally developed back in the Qt3 days, has outlived its usefulness now that we have QDirIterator. The section on Iteration is new, and there is no longer a section devoted to the rarely used Visitor pattern. Instead, we emphasize the Iterator pattern.

Some classes we placed in our libraries have been simplified or adapted to use the capabilities of the newest Qt components. We show new smart and shared pointers and how to use them.

More design patterns have been introduced and described. For each pattern, we have either provided an implementation (perhaps as an exercise) or, where appropriate, we have pointed out the Qt classes that implement or use the pattern.

Tips and best practices have been taken from various sources, including Nokia's official Qt training material, and are made available to you here. All of the examples in this edition have been tested with Qt 4.7.

1 Make sure that the libphonon-dev package has been installed if you plan to work with those materials.