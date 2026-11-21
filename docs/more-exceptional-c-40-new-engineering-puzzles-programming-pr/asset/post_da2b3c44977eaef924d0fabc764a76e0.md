
The iosfwd header does contain bona fide forward declarations. The string header does not. This is all you can do and still be portable. Fortunately, forward-declaring string and ostream isn’t too much of an issue in practice, because they’re generally small and widely used. The same is true for most standard headers. However, beware the pitfalls, and don’t be tempted to start forward-declaring templates, or anything else, that belongs to namespace std. That’s a high and solemn privilege reserved for the compiler and library writers, and them alone.

Guideline Never #include a header when a forward declaration will suffice. Prefer to #include only <iosfwd> when the complete definition of a stream is not needed.

See also Exceptional C++ [Sutter00] Item 26.

## Item 38: Typedef Difficulty: 3

Why use typedef? Besides the many traditional reasons, we’ll consider typedef techniques that make using the C++ standard library safer and easier.

- 1. Why use typedef? Name as many situations/reasons as you can.
- 2. Why is typedef such a good idea in code that uses standard (STL) containers?

### SOLUTION

### Typedef: Controlling What’s in a Name

To recap, writing typedef allows you to assign another equivalent name for a type. For example,

```
typedef vector< vector<int> > IntMatrix;
```

lets you write the simpler IntMatrix in place of the more verbose vector< vector<int> > .

- 1. Why use typedef? Name as many situations/reasons as you can.

Here are several “abilities.”

### Typeability

Shorter names are easier to type.

### Readability

Typedefs can make code, especially long template type names, much more readable. For a simple example, a public newsgroup posting asked what the following code meant:

```
int (*t(int))(int *);
```

If you're used to reading C declarations just like you'd read a Victorian English novel (that is, dense and verbose prose that at times feels like slogging through ankle-deep sucking muck), you know the answer and you're fine. If you're not, typedefs really help, even with as meaningless a typedef name as Func:

```
typedef int (*Func)(int *);
Func t(int );
```

Now it's clearer that this is a function declaration, for a function named t that takes an int and returns a pointer to a function that takes an int * and returns an int. (Say that three times fast.) In this case, the typedef is easier to read than the English.

Typedefs can also add semantic meaning. For example, “PhoneBook” is much easier to understand than “map< string, string>,” where the latter has little semantic content and could mean nearly anything.

### Communication

Typedefs can help to communicate intent. For example, instead of littering the program with lots of unadorned ints, it can be clearer to give the types names, even though at heart they still are just ints. Compare this:

```
int x;
int y;
y = x * 3; // might be okay -- who knows?
```

with this:

```
typedef int Inches;
typedef int Dollars;
```

```
Inches x;
Dollars y;
y = x * 3; // hmmm...?
```

Which would you prefer to read if you were the maintenance programmer?

### Portability

If you use typedef'd names for platform-specific or otherwise nonportable names, you'll find it easier to move to new platforms. After all, it's easier to write this:

```
#if defined USING_COMPILER_A
    typedef int32 Int32;
    typedef _int64 Int64;
#elif defined USING_COMPILER_B
    typedef int Int32;
    typedef long long Int64;
#endif
```

than search-and-replace for one of the system-specific names throughout your code. The typedef names help to insulate your code from simple platform dependencies. (For reasons why you might not want to use #define for this purpose, however, turn to Item 35.)

### 2. Why is typedef such a good idea in code that uses standard (STL) containers?

### Flexibility

Changing a typedef name in one place is easier than changing all its uses throughout the code. For example, consider the following code:

```
void f( vector<Customer>& custs )
{
    vector<Customer>::iterator i = custs.begin();
    ...
}
```

What if, a few months later, we find out that vector isn't the right container after all? If we're storing huge quantities of Customer objects, the fact that vector's storage is contiguous may be a disadvantage and we might like to switch to deque instead. Or if we find ourselves frequently inserting/removing elements from the middle, we might like to switch to list instead.

In the above code, we'd have to make that change everywhere the type name "vector<Customer>" appears. How much easier it would be if we had only written:

```
typedef vector<Customer> Customers;
typedef Customers::iterator CustIter;
...
void f( Customers& custs )
{
    CustIter i = custs.begin();
} ...
```

and only needed to change the typedef to list<Customer> or deque<Customer>! Of course, it is not always this easy—for example, our code might be relying on the Customers::iterator being a random-access iterator, which a list<Customers>::iterator is not. But the typedef still insulates us from a lot of tedious changes that would be necessary otherwise.

### Traitability

The traits idiom is a powerful way to associate information with a type, and if you want to customize standard containers or algorithms, you'll often need to provide traits. See the coverage of traits in the Generic Programming section of this book, and consider also the case-insensitive string example from Exceptional C++ [Sutter00] Items 2 and 3, where we defined our own char_traits replacement.

### Summary

Most uses of typedef fall into one of these categories. In general, typedef makes code easier to write, easier to read, and easier to change through the proverbial “additional level of indirection”—in this case, an indirection in name only is still as sweet.

## Item 39: Namespaces, Part 1: Using-Declarations and Using-Directives DIFFICULTY: 2

Standard C++ includes support for namespaces and name visibility control with using-declarations and using-directives. This Item provides a quick recap, laying the groundwork for the next Item’s practical application.

What are using-declarations and using-directives, and how are they used? Give examples. Which is order-dependent?

### SOLUTION

Although C++ changed greatly during standardization, few of the changes the committee made are likely to break existing code. There is one change, however, that will cause nearly all earlier C++ code to fail to compile—the addition of namespaces and, particularly, the fact that the whole C++ standard library now lives in namespace std.

If you are a C++ programmer and this hasn’t troubled you yet, it probably will soon, because the newest releases of most compilers have conformed to this change. As you start upgrading to the latest release of your compiler, or stop using legacy (and now nonstandard) pre-namespace headers, your code will be forced to adapt.

What are using-declarations and using-directives, and how are they used? Give examples. Which is order-dependent?

### Using-Declarations

A _using-declaration_ creates a local synonym for a name actually declared in another namespace. For the purposes of overloading and name resolution, a using-declaration works just like any declaration.

```cpp
// Example 39-1(a)
//
namespace A
{
    int f( int );
    int i;
}

using A::f;

int f( int );

int main()
{
    f( 1 );    // ambiguous: A::f( ) or ::f( )?

    int i;
    using A::i; // error, double declaration (just as
    // writing "int i;" again would be)
}
```

A using-declaration brings in only names whose declarations have already been seen. For example:

```cpp
// Example 39-1(b)
//
namespace A
{
    class X {};
    int Y();
    int f( double );
}

using A::X;
using A::Y; // only function A::Y(), not class A::Y
using A::f; // only A::f(double), not A::f(int)

namespace A
{
    class Y {};
    int f( int );
}

int main()
{
    X x; // OK, X is a synonym for A::X

    Y y; // error, A::Y not visible because the
         // using-declaration preceded the
         // actual declaration that's wanted

    f( 1 ); // oops: this uses a silent implicit
            // conversion and calls A::f(double),
            // NOT A::f(int), because only the
            // first A::f() declaration had been
            // seen at the point of the using-
            // declaration for the name A::f
}
```

This feature makes using-declarations order-dependent, particularly when using names from a namespace split across a group of header files. The order of header inclusion, specifically which headers are included before and after the using-declaration, affects which names the using-declaration brings into scope. Of course, namespace std just happens to fit the description “a namespace split across a group of header files.” More on this in the next Item.

### Using-Directives

A using-directive allows all names in another namespace to be used in the scope of the using-directive. Unlike a using-declaration, a using-directive brings in names declared both before _and_ after the using-directive. Of course, the name’s declaration still has to be seen before the name can be used. For example:

```cpp
// Example 39-1(c)
//
namespace A
{
    class X {};
    int f( double );
}
```
