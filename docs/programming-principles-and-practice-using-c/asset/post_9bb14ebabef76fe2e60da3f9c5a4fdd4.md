
(that is, `program_name` before `v`) and destroyed in the reverse order (that is, `v` before `program_name`).

When someone calls `f()`, first `s` is constructed; that is, `s` is initialized to the empty string. It will live until we return from `f()`.

Each time we enter the block that is the body of the `while`-loop, `stripped` and `not_letters` are constructed. Since `stripped` is defined before `not_letters`, `stripped` is constructed before `not_letters`. They live until the end of the loop, where they are destroyed in the reverse order of construction (that is, `not_letters` before `stripped`) before the condition is reevaluated. So, if ten strings are seen before we encounter the string `quit`, `stripped` and `not_letters` will each be constructed and destroyed ten times.

Each time we reach the `for`-loop, `i` is constructed. Each time we exit the `for`-loop, `i` is destroyed before we reach the `v.push_back(stripped);` statement.

Please note that compilers (and linkers) are clever beasts and they are allowed to – and do – optimize code as long as the results are equivalent to what we have described here. In particular, compilers are clever at not allocating and deallocating memory more often than is really necessary.

### 8.6.1 Expression evaluation

The order of evaluation of sub-expressions is governed by rules designed to please an optimizer rather than to make life simple for the programmer. That’s unfortunate, but you should avoid complicated expressions anyway, and there is a simple rule that can keep you out of trouble: if you change the value of a variable in an expression, don’t read or write it twice in that same expression. For example:

```
v[i] = ++i;        // don't: undefined order of evaluation
v[++i] = i;        // don't: undefined order of evaluation
int x = ++i + ++i; // don't: undefined order of evaluation
cout << ++i << ' ' << i << '\n'; // don't: undefined order of evaluation
f(++i,++i);        // don't: undefined order of evaluation
```

Unfortunately, not all compilers warn if you write such bad code; it’s bad because you can’t rely on the results being the same if you move your code to another compiler, use a different compiler, or use a different optimizer setting. Compilers really differ for such code; just don’t do it.

Note in particular that `=` (assignment) is considered just another operator in an expression, so there is no guarantee that the left-hand side of an assignment is evaluated before the right-hand side. That’s why `v[t+i] = i` is undefined.

### 8.6.2 Global initialization

Global variables (and namespace variables; see §8.7) in a single translation unit are initialized in the order in which they appear. For example:

```
// file f1.cpp
int x1 = 1;
int y1 = x1+2;   // y1 becomes 3
```

This initialization logically takes place “before the code in main() is executed.” Using a global variable in anything but the most limited circumstances is usually not a good idea. We have mentioned the problem of the programmer having no really effective way of knowing which parts of a large program read and/or write a global variable (§8.4). Another problem is that the order of initialization of global variables in different translation units is not defined. For example:

```
// file f2.cpp
extern int y1;
int y2 = y1+2;   // y2 becomes 2 or 5
```

Such code is to be avoided for several reasons: it uses global variables, it gives the global variables short names, and it uses complicated initialization of the global variables. If the globals in file f1.cpp are initialized before the globals in f2.cpp, y2 will be initialized to 5 (as a programmer might naively and reasonably expect). However, if the globals in file f2.cpp are initialized before the globals in f1.cpp, y2 will be initialized to 2 (because the memory used for global variables is initialized to 0 before complicated initialization is attempted). Avoid such code, and be very suspicious when you see global variables with nontrivial initializers; consider any initializer that isn’t a constant expression complicated.

But what do you do if you really need a global variable (or constant) with a complicated initializer? A plausible example would be that we wanted a default value for a Date type we were providing for a library supporting business transactions:

```
const Date default_date(1970,1,1);   // the default date is January 1, 1970
```

How would we know that default_date was never used before it was initialized? Basically, we can’t know, so we shouldn’t write that definition. The technique that we use most often is to call a function that returns the value. For example:

```
const Date default_date()   // return the default Date
{
    return Date(1970,1,1);
}
```

This constructs the Date every time we call default_date(). That is often fine, but if default_date() is called often and it is expensive to construct Date, we’d like to construct the Date once only. That is done like this:

```
const Date& default_date()
{
    static const Date dd(1970,1,1); // initialize dd first time we get here
    return dd;
}
```

A static local variable is initialized (constructed) only the first time its function is called. Note that we returned a reference to eliminate unnecessary copying and, in particular, we returned a **const** reference to prevent the called function from accidentally changing the value. The arguments about how to pass an argument (§8.5.6) also apply to returning values.

## 8.7 Namespaces

We use blocks to organize code within a function (§8.4). We use classes to organize functions, data, and types into a type (Chapter 9). A function and a class both do two things for us:

- They allow us to define a number of “entities” without worrying that their names clash with other names in our program.
- They give us a name to refer to what we have defined.

What we lack so far is something to organize classes, functions, data, and types into an identifiable and named part of a program without defining a type. The language mechanism for such grouping of declarations is a *namespace*. For example, we might like to provide a graphics library with classes called **Color**, **Shape**, **Line**, **Function**, and **Text** (see Chapter 13):

```
namespace Graph_lib {
struct Color { /* ... */ };
struct Line { /* ... */ };
struct Shape { /* ... */ };
struct Function : Shape { /* ... */ };
struct Text : Shape { /* ... */ };
// ...
int gui_main() { /* ... */ }
}
```

Most likely somebody else in the world has used those names, but now that doesn’t matter. You might define something called **Text**, but our **Text** doesn’t interfere. **Graph_lib::Text** is one of our classes and your **Text** is not. We have a problem only if you have a class or a namespace called **Graph_lib** with **Text** as its member. Graph_lib is a slightly ugly name; we chose it because the “pretty and obvious” name Graphics had a greater chance of already being used somewhere.

Let’s say that your Text was part of a text manipulation library. The same logic that made us put our graphics facilities into namespace Graph_lib should make you put your text manipulation facilities into a namespace called something like TextLib:

```
namespace TextLib {
class Text { /* ... */ };
class Glyph { /* ... */ };
class Line { /* ... */ };
// ...
}
```

Had we both used the global namespace, we could have been in real trouble. Someone trying to use both our libraries would have had really bad name clashes for Text and Line. Worse, if we both had users for our libraries we would not have been able to change our names, such as Line and Text, to avoid clashes. We avoided that problem by using namespaces; that is, our Text is Graph_lib::Text and yours is TextLib::Text. A name composed of a namespace name (or a class name) and a member name combined by :: is called a fully qualified name.

### 8.7.1 using declarations and using directives

Writing fully qualified names can be tedious. For example, the facilities of the C++ standard library are defined in namespace std and can be used like this:

```
#include<string> // get the string library
#include<iostream> // get the iostream library

int main()
{
    std::string name;
    std::cout << "Please enter your first name\n";
    std::cin >> name;
    std::cout << "Hello, " << name << '\n';
}
```

Having seen the standard library string and cout thousands of times, we don’t really want to have to refer to them by their “proper” fully qualified names std::string and std::cout all the time. A solution is to say that “by string, I mean std::string,” “by cout, I mean std::cout,” etc.:
