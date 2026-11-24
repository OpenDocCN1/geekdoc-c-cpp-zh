The part .x = 0 is called a designated initializer. It gives us the power to explicitly name the member we wish to initialize. For all those thinking about what’s new about this, I use it in my C++ code all the time. Compilers provided this feature as a compiler extension, but it was not part of the C++ standard. I remember years back, I worked on a new C++ project. I had used designated initializers more or less all the time when I hit a compile error that took me a while to understand. The compiler in the new project did not support designated initializers. Well, as that compiler was freshly on the market, its name was Clang, I assumed the implementation was incomplete. It took me a while to understand that GCC-provided designated initializers are a compiler extension and they are not C++.

# 8.2.2 Designated Initializers in C++20

The good news now is that C++20 brings us designated initializers in C++. The example I shared Listing 8.4 on page 225 works in C++20 without any compiler extension. For those of you who know how they work in C, there are a couple of differences, mostly because C++ has objects with constructors:

+   - All or none. If we opt-in for initializing an aggregate with designated initializers, all values we provide must use the designated initializer syntax.

+   - The designated initializers must appear in the declaration order of the data members. The compiler evaluates them from left to right.

+   - Designators must be unique. In C, you can list the same designator multiple times, which seems to have no benefit in C++ and only causes questions like how often the constructor is called for that designator’s type.

+   - We can use brace-or-equal initialization in C++, while C allows only equal initialization.

+   - When we need to nest designators, we need equal-or-brace initialization.

Please note that regardless of whether we use designated initializers, the curly braces surrounding all the initializers form a braced initialization, prohibiting narrowing.