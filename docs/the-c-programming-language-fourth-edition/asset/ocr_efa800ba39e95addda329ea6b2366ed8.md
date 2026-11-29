deallocating them. This is done with the delete operator and relies critically on Shape's virtual destructor. Because that destructor is virtual, delete invokes the destructor for the most derived class. This is crucial because a derived class may have acquired all kinds of resources (such as file handles, locks, and output streams) that need to be released. In this case, a Smiley deletes its eyes and mouth objects.

Experienced programmers will notice that I left open two obvious opportunities for mistakes:

+   - A user might fail to delete the pointer returned by read_shape().
+   - The owner of a container of Shape pointers might not delete the objects pointed to.

In that sense, functions returning a pointer to an object allocated on the free store are dangerous.

# A Tour of C++: Abstraction Mechanisms

# Chapter 3

One solution to both problems is to return a standard-library unique_ptr (§5.2.1) rather than a
“naked pointer” and store unique_ptrs in the container:

```
unique_ptr<Shape> read_shape(istream& is) // read shape descriptions
from input stream is
{
// read shape header from is and find its Kind k
```