and against using them. You also learned that, in general, you should avoid the use of casts.

# Q&A

Q. Is it okay to modify the contents of a `const` object by casting a pointer or reference to it using `const_cast`?

A. Most definitely not. The result of such an operation is not defined and is certainly not desired.

Q. I need a `Bird*` but have a `Dog*` at hand. The compiler does not allow me to use the pointer to the `Dog` object as a `Bird*`. However, when I use `reinterpret_cast` to cast the `Dog*` to `Bird*`, the compiler does not complain, and it seems that I can use this pointer to call `Bird`'s member function, `Fly()`. Is this okay?

A. Again, definitely not. `reinterpret_cast` changes only the interpretation of the pointer; it does not change the object being pointed to (which is still a `Dog`). Calling a `Fly()` function on a `Dog` object will not give the results you are looking for, and it could possibly cause an application failure.

Q. I have a `Derived` object being pointed to by an `objBase` that is a `Base*`. I am sure that `objBase` points to a `Derived` object, so do I really need to use `dynamic_cast`?

A. Because you are sure that the object being pointed to is a `Derived` type, you can improve runtime performance by using `static_cast`.

Q. C++ provides casting operators, but I am advised to avoid using them as much as possible. Why is that?

A. Casting operators are useful when integrating legacy code, but you don't need them in well-programmed, modern C++ applications in most cases.

# Workshop

The workshop contains quiz questions to help solidify your understanding of the material covered and exercises to provide you with experience in using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before going to the next lesson.

# Quiz

+   1. You have a base class object pointer `objBase`. What cast would you use to determine whether it is a `Derived1` type or a `Derived2` type?
+   2. You have a `const` reference to an object and have tried calling a public member function that you wrote. The compiler does not allow this because the function in question is not a `const` member. Would you correct the function, or would you use `const_cast`?
+   3. True or false: `reinterpret_cast` should be used only when `static_cast` does not work and the cast is known to be required and safe.
+   4. True or false: Many instances of `static_cast`-based conversions, especially between