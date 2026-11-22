To check whether one of the above optimizations is applied, increment a static container in every constructor, destructor, and in assignment operators of the returned object class. In case no optimization is applied, resort to one of the following alternative techniques:

+   - Make void the function return type, and add to it a passed-by-reference argument, acting as return value.
+   - Transform the function into a constructor of the return type, taking the same function arguments.
+   - Make the function return an object of an auxiliary type, that steals the resources from the return object and passes them to the destination object, without copying their contents.
+   - Use an expression template, that is an advanced technique, part of the programming paradigm called template metaprogramming.
+   - If using the C++0x standard, use an rvalue reference.

# Moving declarations outside loops

**If a variable is declared in the body of a loop, and an assignment to it costs less than a construction plus a destruction, move that declaration before the loop.**

If the variable is declared in the body of a loop, the associated object is constructed and destructed at every iteration, while if it is outside the loop, such object is constructed and destructed only once, but is presumably assigned one more time in the body of the loop.

Though, in many cases, an assignment costs exactly as much as a pair construction+destruction, and thus in such cases there is no gain in moving the declaration outside the loop and adding an assignment inside.

# Assignment operator

**In an assignment operator overload (operator=), if you are sure that it will never throw exceptions, copy every member variable, instead of using the copy&swap idiom.**

The most efficient way to copy an object is to imitate an appropriate initialization list of a copy constructor, that is, first, to call the analogous member functions of the base classes, and then to copy every member variable, in declaration order.