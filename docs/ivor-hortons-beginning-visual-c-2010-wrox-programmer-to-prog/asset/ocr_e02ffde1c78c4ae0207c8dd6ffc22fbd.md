# # Templates for Function Objects

A class that defines function objects is typically defined by a template, for the obvious reason that it allows function objects to be defined that will work with a variety of argument types. Here's a template for the Area class that you saw earlier:

```
```cpp
template<class T> class Area
{
public:
    T operator()(T length, T width) { return length*width; }
};
```
```

This template will allow you to define function objects to calculate areas with the dimensions of any numeric type. You could define the printArea() function that you saw earlier as a function template:

```
```cpp
template<class T> void printArea(T length, T width, Area<T> area)
{
    cout << "Area is " << area(length, width);
}
```
```

Now, you can call to the printArea() function like this:

```
```cpp
printArea(1.5, 2.5, Area<double>());
printArea(100, 50, Area<int>());
```
```

Function objects are applied extensively with the Standard Template Library that you will learn about in Chapter 10, so you will see practical examples of their use in that context.

# # USING CLASSES

I've touched on most of the basic aspects of defining a native C++ class, so maybe we should look at how a class might be used to solve a problem. The problem has to be simple in order to keep this book down to a reasonable number of pages, so we'll consider problems in which we can use an extended version of the CBox class.

# # The Idea of a Class Interface

The implementation of an extended CBox class should incorporate the notion of a class interface. You are going to provide a tool kit for anyone wanting to work with CBox objects, so you need to assemble a set of functions that represents the interface to the world of boxes. Because the interface will represent the only way to deal with CBox objects, it needs to be defined to cover adequately the likely things one would want to do with a CBox object, and be implemented, as far as possible, in a manner that protects against misuse or accidental errors.

The first question that you need to consider in designing a class is the nature of the problem you intend to solve, and, from that, determine the kind of functionality you need to provide in the class interface.