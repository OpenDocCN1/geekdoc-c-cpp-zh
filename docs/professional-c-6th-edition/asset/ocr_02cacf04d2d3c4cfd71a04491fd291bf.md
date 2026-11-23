This code first defines two mixin classes: Mixin1 and Mixin2. They are kept pretty simple for this example. Their constructor accepts an integer, which is stored, and they have a function to print information about a specific instance of the class. The MyClass variadic template uses a parameter pack typename... Mixins to accept a variable number of mixin classes. The class then inherits from all those mixin classes, and the constructor accepts the same number of arguments to initialize each inherited mixin class. Remember that the ... expansion operator basically takes what is on the left of the operator and repeats it for every template parameter in the pack, separated by commas. The class can be used as follows:

```
MyClass<Mixin1, Mixin2> a { Mixin1 { 11 }, Mixin2 { 22 } };
a.mixin1Func();
a.mixin2Func();

MyClass<Mixin1> b { Mixin1 { 33 } };
b.mixin1Func();
//b.mixin2Func(); // Error: does not compile.

MyClass<> c;
//c.mixin1Func(); // Error: does not compile.
//c.mixin2Func(); // Error: does not compile.
```

When you try to call mixin2Func() on b, you will get a compilation error because b is not inheriting from the Mixin2 class. The output of this program is as follows:

```
Mixin1: 11
Mixin2: 22
Mixin1: 33
```

# Fold Expressions

C++ supports fold expressions. This makes working with parameter packs in variadic templates much easier. Fold expressions can be used to apply a certain operation to every value of a parameter pack, to reduce all values in a parameter pack to a single value, and more.

The following table lists the four types of folds that are supported. In this table, Θ can be any of the following operators: + - * / % ^ & | << >> += -= *= /= %= ^= &= |= <=> >>= == != < > <= >= == || | .* ->*.

| NAME | EXPRESSION | IS EXPANDED TO |
|---|---|---|
| Unary right fold | (pack Θ ...) | pack₀ Θ (... Θ (packₙ₋₁ Θ packₙ)) |
| Unary left fold | (... Θ pack) | ((pack₀ Θ pack₁) ... Θ) Θ packₙ |
| Binary right fold | (pack Θ ... Θ init) | pack₀ Θ (... Θ (packₙ₋₁ Θ (packₙ Θ init))) |
| Binary left fold | (init Θ ... Θ pack) | (((init Θ pack₀) Θ pack₁) Θ ... ) Θ packₙ |

Let's look at some examples. Earlier, the processValue() function template was defined recursively as follows:

```
void processValues() { /* Nothing to do in this base case.*/ }
```