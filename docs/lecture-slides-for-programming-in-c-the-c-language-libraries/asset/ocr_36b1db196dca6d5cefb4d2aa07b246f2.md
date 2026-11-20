# Lambda Expressions

+   - lambda expression consists of:
+     1. introducer: capture list in square brackets
+     2. declarator: parameter list in parentheses followed by return type using trailing return-type syntax
+     3. compound statement in brace brackets
+   - capture list specifies objects to be captured as data members
+   - declarator specifies parameter list and return type of function-call operator
+   - compound statement specifies body of function-call operator
+   - if no declarator specified, defaults to ()
+   - if no return type specified, defaults to type of expression in return statement, or void if no return statement
+   - when evaluated, lambda expression yields object called closure (which is essentially a functor)
+   - examples:

```
[] (double x) ->int{return floor(x); }
[] (int x, int y) {return x < y;}
[] {std::cout << "Hello, World!\n";}
```