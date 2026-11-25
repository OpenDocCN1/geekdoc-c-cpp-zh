The first line of this definition tells us that this is a function (that’s what the parentheses mean), that it is called square, that it takes an int argument (here, called x), and that it returns an int (the type of the result always comes first in a function declaration); that is, we can use it like this:

```
int main()
{
    cout << square(2) << "\n"; // print 4
    cout << square(10) << "\n"; // print 100
}
```

We don’t have to use the result of a function call, but we do have to give a function exactly the arguments it requires. Consider:

```
square(2); // probably a mistake: unused return value
int v1 = square(); // error: argument missing
int v2 = square; // error: parentheses missing
int v3 = square(1,2); // error: too many arguments
int v4 = square("two"); // error: wrong type of argument – int expected
```

Many compilers warn against unused results, and all give errors as indicated. You might think that a compiler should be smart enough to figure out that by the string "two" you really mean the integer 2. However, a C++ compiler deliberately isn’t that smart. It is the compiler’s job to do exactly what you tell it to do to after verifying that your code is well formed according to the definition of C++. If the compiler guessed about what you meant, it would occasionally guess wrong, and you – or the users of your program – would be quite annoyed. You’ll find it hard enough to predict what your code will do without having the compiler "help you" by second-guessing you.

The function body is the block (§4.4.2) that actually does the work.

```
{
    return x*x; // return the square of x
}
```

For square, the work is trivial: we produce the square of the argument and return that as our result. Saying that in C++ is easier than saying it in English. That’s typical for simple ideas. After all, a programming language is designed to state such simple ideas simply and precisely.

The syntax of a function definition can be described like this:

```
type identifier ( parameter-list ) function-body
```