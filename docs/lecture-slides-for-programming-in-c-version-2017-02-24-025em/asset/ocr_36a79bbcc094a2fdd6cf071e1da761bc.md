+   - std::endl is not some kind of string constant
+   - std::endl is stream manipulator and declared as
+     std::ostream& std::endl (std::ostream&)
+   - inserting endl to stream always (regardless of operating system)
+     equivalent to outputting single newline character '\n' followed by flushing
+     stream
+   - flushing of stream can incur very substantial overhead; so only flush when
+     strictly necessary