
Such a `constexpr` object can now be used, e.g., to create an array big enough to store the matrix in linear form:

```
int linearizedMatrix[matrix.getSize()]; // OK
```

Compiler-generated (either implicitly or explicitly using `=default`) member functions, such as default constructors, destructors, assignment operators, and so on, are automatically `constexpr` unless the class contains data members where those member functions are not `constexpr`.

The definition of `constexpr` and `consteval` member functions must be available for the compiler so they can be evaluated at compile time. This means that if the class is defined in a module, such member functions must be defined in the module interface file, not in a module implementation file.

> NOTE Several classes from the Standard Library are `constexpr` and so can be used within other `constexpr` functions and classes. Examples are `std::vector` (Chapter 1), `optional` (Chapter 1), `string` (Chapter 2, “Working with Strings and String Views”), `unique_ptr` (Chapter 7, since C++23), `bitset` (Chapter 18, “Standard Library Containers”), and `variant` (Chapter 24, “Additional Vocabulary Types”).

## DIFFERENT KINDS OF DATA MEMBERS

C++ gives you many choices for data members. In addition to declaring simple data members in your classes, you can create `static` data members that all objects of the class share, `const` members, reference members, reference-to-`const` members, and more. This section explains the intricacies of these different kinds of data members.

### static Data Members

Sometimes giving each object of a class a copy of a variable is overkill or won’t work. The data member might be specific to the class, but not appropriate for each object to have its own copy. For example, you might want to give each spreadsheet a unique numerical identifier. You would need a counter that starts at 0 from which each new object could obtain its ID. This spreadsheet counter really belongs to the `Spreadsheet` class, but it doesn’t make sense for each `Spreadsheet` object to have a copy of it, because you would have to keep all the counters synchronized somehow. C++ provides a solution with `static` data members. A `static` data member is a data member associated with a class instead of an object. You can think of `static` data members as global variables specific to a class. Here is the `Spreadsheet` class definition, including the new `static` counter data member:

```
export class Spreadsheet {
// Omitted for brevity
private:
static std::size_t ms_counter;
};
```

In addition to listing `static` class members in the class definition, you will have to allocate space for them in a source file, usually the source file in which you place your class member function definitions. You can initialize them at the same time, but note that unlike normal variables and data members, they are initialized to 0 by default. Static pointers are initialized to nullptr. Here is the code to allocate space for, and zero-initialize, ms_counter:

```
size_t Spreadsheet::ms_counter;
```

Static data members are zero-initialized by default, but if you want, you can explicitly initialize them to 0 as follows:

```
size_t Spreadsheet::ms_counter { 0 };
```

This code appears outside of any function or member function bodies. It's almost like declaring a global variable, except that the Spreadsheet:: scope resolution specifies that it's part of the Spreadsheet class.

Just as for normal data members, access control specifiers apply to static data members as well. You could make the ms_counter data member public, but, as you already know, it's not recommended to have public data members (const static data members discussed in an upcoming section are an exception). You should grant access to data members through public getters and setters. If you want to grant access to static data members, you can provide public static get/set member functions.

### Inline Variables

You can declare your static data members as inline. The benefit of this is that you do not have to allocate space for them in a source file. Here's an example:

```
export class Spreadsheet
{
    // Omitted for brevity
private:
    static inline std::size_t ms_counter { 0 };
};
```

Note the inline keyword. With this class definition, the following line can be removed from the source file:

```
size_t Spreadsheet::ms_counter;
```

### Accessing static Data Members from within Class Member Functions

You can use static data members as if they were regular data members from within class member functions. For example, you might want to create an m_id data member for the Spreadsheet class and initialize it from ms_counter in the Spreadsheet constructor. Here is the Spreadsheet class definition with an m_id member:

```
export class Spreadsheet
{
public:
    // Omitted for brevity
    std::size_t getId() const;
private:
    // Omitted for brevity
    static inline std::size_t ms_counter { 0 };
    std::size_t m_id { 0 };
};
```

Here is an implementation of the Spreadsheet constructor that assigns the initial ID:

```
Spreadsheet::Spreadsheet(size_t width, size_t height)
    : m_id{ ms_counter++ }, m_width{ width }, m_height{ height }
{
    // Omitted for brevity
}
```

As you can see, the constructor can access ms_counter as if it were a normal member. The copy constructor should also assign a new ID. This is handled automatically because the Spreadsheet copy constructor delegates to the non-copy constructor, which creates the new ID.

For this example, assume that once an ID is assigned to an object, it never changes. So, you should not copy the ID in the copy assignment operator. Thus, it's recommended to make m_id a const data member:

```
export class Spreadsheet
{
    private:
        // Omitted for brevity
        const std::size_t m_id{ 0 };
};
```

Since const data members cannot be changed once created, it's, for example, not possible to initialize them inside the body of a constructor. Such data members must be initialized either directly inside the class definition or in the ctor-initializer of a constructor. This also means you cannot assign new values to such data members in an assignment operator. This is not a problem for m_id, because once a Spreadsheet has an ID, it'll never change. However, depending on your use case, if this makes your class unassignable, the assignment operator is typically explicitly deleted.

### constexpr static Data Members

Data members in your class can be declared const or constexpr, meaning they can't be changed after they are created and initialized. You should use static constexpr (or constexpr static) data members in place of global constants when the constants apply only to the class, also called class constants. static constexpr data members of integral types and enumerations can be defined and initialized inside the class definition even without making them inline variables. For example, you might want to specify a maximum height and width for spreadsheets. If the user tries to construct a spreadsheet with a greater height or width than the maximum, the maximum is used instead. You can make the maximum height and width static constexpr members of the Spreadsheet class:

```
export class Spreadsheet
{
    public:
        // Omitted for brevity
        static constexpr std::size_t MaxHeight { 100 };
        static constexpr std::size_t MaxWidth { 100 };
};
```

You can use these new constants in your constructor as follows:

```
Spreadsheet::Spreadsheet(size_t width, size_t height)
    : m_id{ ms_counter++ }
, m_width { std::min(width, MaxWidth) } // std::min() defined in <algorithm>
 , m_height { std::min(height, MaxHeight) } }
 {
 // Omitted for brevity
 }
```

> NOTE Instead of automatically clamping the width and height to their maximum,
> you could also decide to throw an exception when the width or height exceed
> their maximum. However, the destructor will not be called when you throw an
> exception from a constructor, so you need to be careful with this. This is further
> explained in Chapter 14, which discusses error handling in detail.

Such constants can also be used as default values for parameters. Remember that you can only give
default values for a continuous set of parameters starting with the rightmost parameter. Here is
an example:

```
export class Spreadsheet
{
public:
 explicit Spreadsheet(
 std::size_t width = MaxWidth, std::size_t height = MaxHeight);
};
 // Omitted for brevity
```

### Accessing static Data Members from Outside Class Member Functions

As mentioned earlier, access control specifiers apply to static data members: MaxWidth and
MaxHeight are public, so they can be accessed from outside class member functions by specifying that
the variable is part of the Spreadsheet class using the :: scope resolution operator. For example:

```
printLn("Maximum height is: {}", Spreadsheet::MaxHeight);
```

### Reference Data Members

Spreadsheets and SpreadsheetCells are great, but they don't make a useful application by themselves. You need code to control the entire spreadsheet program, which you could package into a SpreadsheetApplication class. Suppose further that we want each Spreadsheet to store a reference to the application object. The exact definition of the SpreadsheetApplication class is not important at this moment, so the following code simply defines it as an empty class. The Spreadsheet class is modified to include a new reference data member called m_theApp:

```
export class SpreadsheetApplication { };
export class Spreadsheet
{
public:
 Spreadsheet(std::size_t width, std::size_t height,
 SpreadsheetApplication& theApp);
 // Code omitted for brevity.
```
