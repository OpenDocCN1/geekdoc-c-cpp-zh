```
```java
int amountDone = 20;
int amountToDo = 100;
double fractionDone = amountDone / amountToDo;
```
```

Since `amountDone` and `amountToDo` are both `ints`, the division is done as integer division, giving you a value of `0`. (Integer division ditches fractional values, and `0.2` becomes a simple `0`.) This `int` value of `0` is then implicitly converted to a `double` (`0.0`). But that’s probably not what was intended. If we convert either of the parts involved in the division to a `double`, then the division happens with floating-point division instead:

```
```java
int amountDone = 20;
int amountToDo = 100;
double fractionDone = (double)amountDone / amountToDo;
```
```

Now, the conversion of `amountDone` to a `double` is performed first. Division is not defined between a `double` and an `int`, but it is defined between two `doubles`. The program knows it can implicitly convert `amountToDo` to a double to facilitate that. So `amountToDo` is “promoted” to a `double`, and now the division happens between two `doubles` using floating-point division, and the result is `0.2`. At this point, the expression is already a `double`, so no additional conversion is needed to assign the value to `fractionDone`.

Keeping track of how complex expressions work can be tricky. It gets easier with practice, but don’t be afraid to separate parts onto separate lines to make it easier to think through.

# ## OVERFLOW AND ROUNDOFF ERROR

In the math world, numbers can get as big as they need to. Mathematically, integers don’t have an upper limit. But our data types do. A `byte` cannot get bigger than 255, and an `int` cannot represent the number 3 trillion. What happens when we surpass this limit?

Consider this code:

```
```java
short a = 30000;
short b = 30000;
short sum = (short)(a + b); // Too big to fit into a short. What happens?
```
```

Mathematically speaking, it should be 60000, but the computer gives a value of -5536. When an operation causes a value to go beyond what its type can represent, it is called **overflow**. For integer types, this results in wrapping around back to the start of the range—0 for unsigned types and a large negative number for signed types. Stated differently, `int.MaxValue + 1` exactly equals `int.MinValue`. There is a danger in pushing the limits of a data type: it can lead to weird results. The original Pac-Man game had this issue when you go past level 255 (it must have been using a `byte` for the current level). The game went to an undefined level 0, which was glitchy and unbeatable.

Performing a narrowing conversion with a cast is a fast way to cause overflow, so cast wisely.

With floating-point types, the behavior is a little different. Since all floating-point types have a way to represent infinity, if you go too far up or too far down, the number will switch over to the type’s positive or negative infinity representation. Math with infinities just results in more infinities (or NaNs), so even though the behavior is different from integer types, the consequences are just as significant.

Floating-point types have a second category of problems called *roundoff error*. The number 10000 can be correctly represented with a `float`, as can 0.00001. In the math world, you can