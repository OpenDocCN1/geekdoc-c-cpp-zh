
The output of the program now depends on your system. It could, for example, be as follows:

```
Foo::mValue = -9.25596e+61
MyClass::mValue = 1.2
```

This is far from what you would expect. You might assume, based on your ctor-initializer, that mValue is initialized before using mValue in the call to the Foo constructor. But C++ doesn't work that way. The data members are initialized in the order they appear in the definition of the class, not the order in the ctor-initializer! So, in this case, the Foo constructor is called first with an uninitialized mValue.

Note that some compilers issue a warning when the order in the class definition does not match the order in the ctor-initializer.

> WARNING Ctor-initializers initialize data members in their declared order in the class definition, not their order in the ctor-initializer list.

## Copy Constructors

There is a special constructor in C++ called a copy constructor that allows you to create an object that is an exact copy of another object. If you don't write a copy constructor, C++ generates one for you that initializes each data member in the new object from its equivalent data member in the source object. For object data members, this initialization means that their copy constructors are called.

Here is the declaration for a copy constructor in the SpreadsheetCell class:

```
class SpreadsheetCell
{
public:
    SpreadsheetCell(const SpreadsheetCell& src);
    // Remainder of the class definition omitted for brevity
};
```

The copy constructor takes a const reference to the source object. Like other constructors, it does not return a value. Inside the constructor, you should copy all the data members from the source object. Technically, of course, you can do whatever you want in the copy constructor, but it's generally a good idea to follow expected behavior and initialize the new object to be a copy of the old one. Here is a sample implementation of the SpreadsheetCell copy constructor. Note the use of the ctor-initializer.

```
SpreadsheetCell::SpreadsheetCell(const SpreadsheetCell& src)
    : mValue(src.mValue)
{
```

NOTE The `SpreadsheetCell` copy constructor is only shown for demonstration purposes. In fact, in this case, the copy constructor can be omitted because the default compiler-generated one is good enough. However, under certain conditions, this default copy constructor is not sufficient. These conditions are covered in Chapter 9.

Given a set of data members, called m1, m2, ..., mn, the compiler-generated copy constructor can be expressed as follows:

```
classname::classname(const classname& src)
: m1(src.m1), m2(src.m2), ... mn(src.mn) { }
```

Therefore, in most circumstances, there is no need for you to specify a copy constructor!

## When the Copy Constructor Is Called

The default semantics for passing arguments to functions in C++ is pass-by-value. That means that the function or method receives a copy of the value or object. Thus, whenever you pass an object to a function or method, the compiler calls the copy constructor of the new object to initialize it. For example, suppose you have the following `printString()` function accepting a string parameter by value:

```
void printString(string inString)
{
    cout << inString << endl;
}
```

Recall that the C++ `string` is actually a class, not a built-in type. When your code makes a call to `printString()`, passing a string argument, the `string` parameter `inString` is initialized with a call to its copy constructor. The argument to the copy constructor is the `string` you passed to `printString()`. In the following example, the copy constructor is executed for the `inString` object in `printString()` with `name` as its parameter.

```
string name = "heading one";
printString(name); // Copies name
```

When the `printString()` method finishes, `inString` is destroyed. Because it was only a copy of name, name remains intact. Of course, you can avoid the overhead of copy constructors by passing parameters as `const` references.

When returning objects by value from a function, the copy constructor might also get called. This is discussed in the section “Objects as Return Values” later in this chapter.

## Calling the Copy Constructor Explicitly

You can use the copy constructor explicitly as well. It is often useful to be able to construct one object as an exact copy of another. For example, you might want to create a copy of a `SpreadsheetCell` object like this:

```
SpreadsheetCell myCell1(4);
SpreadsheetCell myCell2(myCell1); // myCell2 has the same values as myCell1
```

## Passing Objects by Reference

In order to avoid copying objects when you pass them to functions and methods, you should declare that the function or method takes a *reference* to the object. Passing objects by reference is usually more efficient than passing them by value, because only the address of the object is copied, not the entire contents of the object. Additionally, pass-by-reference avoids problems with dynamic memory allocation in objects, which is discussed in Chapter 9.

When you pass an object by reference, the function or method using the object reference could change the original object. When you are only using pass-by-reference for efficiency, you should preclude this possibility by declaring the object *const* as well. This is known as passing objects by *const* reference and has been done in examples throughout this book.

> **NOTE** For performance reasons, it is best to pass objects by *const* reference instead of by *value*.

Note that the `SpreadsheetCell` class has a number of methods accepting an `std::string_view` as parameter. As discussed in Chapter 2, a `string_view` is basically just a pointer and a length. So, it is very cheap to copy, and is usually passed by value.

Also primitive types, such as `int`, `double`, and so on, should just be passed by value. You don't gain anything by passing such types by `const` reference.

The `doubleToString()` method of the `SpreadsheetCell` class always returns a `string` by value because the implementation of the method creates a local `string` object that at the end of the method is returned to the caller. Returning a reference to this `string` wouldn't work because the `string` to which it references will be destroyed when the function exits.

## Explicitly Defaulted and Deleted Copy Constructor

You can explicitly default or delete a compiler-generated copy constructor as follows:

```
SpreadsheetCell(const SpreadsheetCell& src) = default;
```

or

```
SpreadsheetCell(const SpreadsheetCell& src) = delete;
```

By deleting the copy constructor, the object cannot be copied anymore. This can be used to disallow passing the object by value, as discussed in Chapter 9.

## Initializer-List Constructors

An *initializer-list constructor* is a constructor with an `std::initializer_list<T>` as first parameter, without any additional parameters or with additional parameters having default values. Before you can use the `std::initializer_list<T>` template, you need to include the `<initializer_list>` header. The following class demonstrates its use. The class accepts only an `initializer_list<T>` with an even number of elements; otherwise, it throws an exception.

```
class EvenSequence
{
    public:
    EvenSequence(initializer_list<double> args)
    {
        if (args.size() % 2 != 0) {
            throw invalid_argument("initializer_list should "
            "contain even number of elements.");
        }
        mSequence.reserve(args.size());
        for (const auto& value : args) {
            mSequence.push_back(value);
        }
    }

    void dump() const
    {
        for (const auto& value : mSequence) {
            cout << value << ", ";
        }
        cout << endl;
    }

    private:
    vector<double> mSequence;
};
```

Inside the initializer-list constructor you can access the elements of the initializer-list with a range-based for loop. You can get the number of elements in the initializer-list with the `size()` method.

The `EvenSequence` initializer-list constructor uses a range-based `for` loop to copy elements from the given `initializer_list<T>`. You can also use the `assign()` method of `vector`. The different methods of `vector`, including `assign()`, are discussed in detail in Chapter 17. To give you an idea of the power of a vector, here is the initializer-list constructor using `assign()`:

```
EvenSequence(initializer_list<double> args)
{
    if (args.size() % 2 != 0) {
        throw invalid_argument("initializer_list should "
        "contain even number of elements.");
    }
    mSequence.assign(args);
}
```

EvenSequence objects can be constructed as follows:

```
EvenSequence p1 = {1.0, 2.0, 3.0, 4.0, 5.0, 6.0};
p1.dump();

try {
    EvenSequence p2 = {1.0, 2.0, 3.0};
} catch (const invalid_argument& e) {
    cout << e.what() << endl;
}
```
