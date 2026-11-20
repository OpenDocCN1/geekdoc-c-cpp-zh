# Motivation Behind Rvalue References

+   - Rvalue references were added to the language in C++11 in order to provide support for:
+     1. move operations; and
+     2. perfect forwarding.

+   - A move operation is used to propagate the value from one object to another, much like a copy operation, except that a move operation makes fewer guarantees, allowing for greater efficiency and flexibility in many situations.

+   - Perfect forwarding relates to being able to pass function arguments from a template function through to another function (called by the template function) while preserving certain properties of those arguments.