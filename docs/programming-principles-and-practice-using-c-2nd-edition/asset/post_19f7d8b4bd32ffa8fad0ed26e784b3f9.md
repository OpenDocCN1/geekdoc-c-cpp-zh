
So this call of expression() gets its own activation record, different from the first call of expression(). That’s good or else we’d be in a terrible mess, since left and t will be different in the two calls. A function that directly or (as here) indirectly calls itself is called *recursive*. As we see, recursive functions follow naturally from the implementation technique we use for function call and return (and vice versa).

So, each time we call a function the *stack of activation records*, usually just called the *stack*, grows by one record. Conversely, when the function returns, its record is no longer used. For example, when that last call of expression() returns to primary(), the stack will revert to this:

| | |
|---|---|
| Call of expression(): | ts |
| | left |
| | t |
| | Implementation stuff |
| Call of term(): | ts |
| | left |
| | t |
| | d |
| | Implementation stuff |
| Call of primary(): | ts |
| | t |
| | d |
| | Implementation stuff |

And when that call of primary() returns to term(), we get back to

| | |
|---|---|
| Call of expression(): | ts |
| | left |
| | t |
| | Implementation stuff |
| Call of term(): | ts |
| | left |
| | t |
| | d |
| | Implementation stuff |

And so on. The stack, also called the *call stack*, is a data structure that grows and shrinks at one end according to the rule “Last in, first out.”

Please remember that the details of how a call stack is implemented and used vary from C++ implementation to C++ implementation, but the basics are as outlined here. Do you need to know how function calls are implemented to use them? Of course not; you have done well enough before this implementation subsection, but many programmers like to know and many use phrases like “activation record” and “call stack,” so it’s better to know what they mean.

## 8.5.9 constexpr functions

A function represents a calculation, and sometimes we want to do a calculation at compile time. The reason to want a calculation to be evaluated by the compiler is usually to avoid having the same calculation done millions of times at run time. We use functions to make our calculations comprehensible, so naturally we sometimes want to use a function in a constant expression. We convey our intent to have a function evaluated by the compiler by declaring the function `constexpr`. A `constexpr` function can be evaluated by the compiler if it is given constant expressions as arguments. For example:

```
constexpr double xscale = 10; // scaling factors
constexpr double yscale = 0.8;

constexpr Point scale(Point p) { return (xscale*p.x,yscale*p.y); };
```

Assume that `Point` is a simple `struct` with members `x` and `y` representing 2D coordinates. Now, when we give `scale()` a `Point` argument, it returns a `Point` with coordinates scaled according to the factors `xscale` and `yscale`. For example:

```
void user(Point p1)
{
    Point p2 (10,10);

    Point p3 = scale(p1); // OK: p3 == (100,8); run-time evaluation is fine
    constexpr Point p4 = scale(p2); // p4 == (100,8)

    constexpr Point p5 = scale(p1); // Error: scale (p1) is not a constant
    // expression
    constexpr Point p6 = scale(p2); // p6 == (100,8)
}
```

A constexpr function behaves just like an ordinary function until you use it where a constant is needed. Then, it is calculated at compile time provided its arguments are constant expressions (e.g., p2) and gives an error if they are not (e.g., p1). To enable that, a constexpr function must be so simple that the compiler (every standard-conforming compiler) can evaluate it. In C++11, that means that a constexpr function must have a body consisting of a single return-statement (like scale()); in C++14 we can also write simple loops. A constexpr function may not have side effects; that is, it may not change the value of variables outside its own body, except those it is assigned to or uses to initialize.

Here is an example of a function that violates those rules for simplicity:

```
int glob = 9;

constexpr void bad(int & arg)    // error: no return value
{
    ++arg;                       // error: modifies caller through argument
    glob = 7;                    // error: modifies nonlocal variable
}
```

If a compiler cannot determine that a constexpr function is “simple enough” (according to detailed rules in the standard), the function is considered an error.

## 8.6 Order of evaluation

The evaluation of a program – also called the execution of a program – proceeds through the statements according to the language rules. When this “thread of execution” reaches the definition of a variable, the variable is constructed; that is, memory is set aside for the object and the object is initialized. When the variable goes out of scope, the variable is destroyed; that is, the object it refers to is in principle removed and the compiler can use its memory for something else. For example:

```
string program_name = "silly";
vector<string> v;        // v is global

void f()
{
    string s;            // s is local to f
    while (cin>>s && s!="quit") {
        string stripped;    // stripped is local to the loop
        string not_letters;
        for (int i=0; i<s.size(); ++i)      // i has statement scope
          if (isalpha(s[i]))
            stripped += s[i];
          else
            not_letters += s[i];
        v.push_back(stripped);
        // ...
    }
// ...
}
```

Global variables, such as program_name and v, are initialized before the first statement of main() is executed. They “live” until the program terminates, and then they are destroyed. They are constructed in the order in which they are defined (that is, program_name before v) and destroyed in the reverse order (that is, v before program_name).

When someone calls f(), first s is constructed; that is, s is initialized to the empty string. It will live until we return from f().

Each time we enter the block that is the body of the while-statement, stripped and not_letters are constructed. Since stripped is defined before not_letters, stripped is constructed before not_letters. They live until the end of the loop, where they are destroyed in the reverse order of construction (that is, not_letters before stripped) before the condition is reevaluated. So, if ten strings are seen before we encounter the string quit, stripped and not_letters will each be constructed and destroyed ten times.

Each time we reach the for-statement, i is constructed. Each time we exit the for-statement, i is destroyed before we reach the v.push_back(stripped); statement.

Please note that compilers (and linkers) are clever beasts and they are allowed to – and do – optimize code as long as the results are equivalent to what we have described here. In particular, compilers are clever at not allocating and deallocating memory more often than is really necessary.

### 8.6.1 Expression evaluation

The order of evaluation of sub-expressions is governed by rules designed to please an optimizer rather than to make life simple for the programmer. That’s unfortunate, but you should avoid complicated expressions anyway, and there is a simple rule that can keep you out of trouble: if you change the value of a variable in an expression, don’t read or write it twice in that same expression. For example:

```
v[i] = ++i;        // I don't: undefined order of evaluation
v[++i] = i;        // I don't: undefined order of evaluation
```

```cpp
int x = ++i + ++i;        // don't: undefined order of evaluation
cout << ++i << ' ' << i << '\n';  // don't: undefined order of evaluation
f(++i, ++i);              // don't: undefined order of evaluation
```

Unfortunately, not all compilers warn if you write such bad code; it's bad because you can't rely on the results being the same if you move your code to another computer, use a different compiler, or use a different optimizer setting. Compilers really differ for such code; just don't do it.

Note in particular that = (assignment) is considered just another operator in an expression, so there is no guarantee that the left-hand side of an assignment is evaluated before the right-hand side. That's why v[++i] = i is undefined.

### 8.6.2 Global initialization

Global variables (and namespace variables; see §8.7) in a single translation unit are initialized in the order in which they appear. For example:

```cpp
// file f1.cpp
int x1 = 1;
int y1 = x1+2;        // y1 becomes 3
```

This initialization logically takes place “before the code in main() is executed.”

Using a global variable in anything but the most limited circumstances is usually not a good idea. We have mentioned the problem of the programmer having no really effective way of knowing which parts of a large program read and/or write a global variable (§8.4). Another problem is that the order of initialization of global variables in different translation units is not defined. For example:

```cpp
// file f2.cpp
extern int y1;
int y2 = y1+2;        // y2 becomes 2 or 5
```

Such code is to be avoided for several reasons: it uses global variables, it gives the global variables short names, and it uses complicated initialization of the global variables. If the globals in file f1.cpp are initialized before the globals in f2.cpp, y2 will be initialized to 5 (as a programmer might naively and reasonably expect). However, if the globals in file f2.cpp are initialized before the globals in f1.cpp, y2 will be initialized to 2 (because the memory used for global variables is initialized to 0 before complicated initialization is attempted). Avoid such code, and be very suspicious when you see global variables with nontrivial initializers; consider any initializer that isn’t a constant expression complicated.
