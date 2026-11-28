should look like this:

```
class Expr {
  // ...
public:
  Expr(const char*);
  int eval();
  void print();
};
```

The string argument for the constructor Expr::Expr() is the expression. The function Expr::eval() returns the value of the expression, and Expr::print() prints a representation of the expression on cout. A program might look like this:

```
Expr x("123/4+123-4-3");
cout << "x = " << x.eval() << "\n";
x.print();
```

Define class Expr twice: once using a linked list of nodes as the representation and once using a character string as the representation. Experiment with different ways of printing the expression: fully parenthesized, postfix notation, assembly code, etc.

+   [10] (+2) Define a class Char_queue so that the public interface does not depend on the representation. Implement Char_queue (a) as a linked list and (b) as a vector. Do not worry about concurrency.

+   [11] (+3) Design a symbol table class and a symbol table entry class for some language. Have a look at a compiler for that language to see what the symbol table really looks like.

+   [12] (+2) Modify the expression class from §X.17[11] to handle variables and the assignment operator =. Use the symbol table class from §X.17[11].

+   [13] (+1) Give this program:

```
#include <iostream>
int main()
{
  std::cout << "Hello, world!\n";
}
```

modify it to produce this output:

```
Initialize
Hello, world!
Clean up
```

Do not change main() in any way.

+   [14] (+2) Define two classes, each with a static member, so that the construction of each static member defines a reference to the other. Where might such constructs appear in real code? How can these classes be modified to eliminate the order dependence in the constructors?