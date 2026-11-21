```
void g(Car z) {
    z.brake();
}

void f(Car x, ManualCar y) {
    g(x);
    g(y);
}
```

The function g brakes the car that is its parameter. That parameter can be either a Car or a ManualCar—both know how to brake—or it could be some other subtype of Car whose definition has not yet been seen. This is an example of subtype polymorphism.

More details of subtype polymorphism will be covered in the discussion of Java starting in Chapter 13.

# 8.6 Conclusion

Some languages, such as Prolog, Lisp, and Smalltalk, use dynamic type checking. For them, polymorphism is irrelevant. These languages offer a kind of total freedom—a function can be called with any type of argument, and the suitability of the argument to the function is not checked at compile time. Some programmers value this freedom, but others find that it allows too many errors to go undetected until runtime. Polymorphism is a way of gaining some of the freedom of dynamic type checking without giving up the benefits of static type checking. Polymorphic functions are statically type checked and do not risk type errors at runtime, yet they are flexible enough to handle multiple types.

This chapter discussed four kinds of programming-language phenomena that people sometimes call polymorphism: overloading, parameter coercion, parametric polymorphism, and subtype polymorphism. These phenomena are by no means the only ones included under the heading of polymorphism! Here are just a few other examples:

+   In object-oriented languages, when a variable is an object that can be of different classes, like the parameter z in the function g in the previous example, it is sometimes called a polymorphic variable.

+   In the previous example, ManualCar and Car both use the same definition of the brake function. Java allows subclasses to override such definitions, so ManualCar could have had a specialized implementation of brake. Then the call z.brake() in the example would actually call one of two different