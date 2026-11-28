# ## Multiple and Zero Parameters

Our lambda expressions so far have all had a single parameter. Let’s talk about lambda expressions with zero or many parameters. When you have zero or multiple parameters, the parentheses come back. A lambda expression with two parameters looks like this:

```
(a, b) => a + b
```

A lambda expression with no parameters looks like this:

```
() => 4
```

These two cases require parentheses, but parentheses are always an option:

```
(n) => n % 2 == 0
```

# ## When Type Inference Fails

Sometimes, the compiler cannot infer the parameter types in a lambda expression. If you encounter this, you can name the types explicitly, as you might for a normal method:

```
(int n) => n % 2 == 0
```

Or:

```
(string a, string b) => a + b
```

If the compiler can’t correctly infer the return type of a method, you can write out the return type before the parentheses that contain the parameters like this:

```
bool (n) => n % 2 == 0
```

Or:

```
bool (int n) => n % 2 == 0
```

In all of these cases, parentheses are required.

# ## Discards

Lambdas are often used in places where the code demands certain parameters but where you may not need all of them. If so, you can use discards for those parameters with either of the following two forms:

```
(_ , _) => 1
```

```
(int _, int _) => 1
```

# ## LAMBDA STATEMENTS

Most of the time, when you want a simple single-use method, an expression is all you need, and lambda expressions are a good fit. You can use a lambda statement in the rare cases where a statement or several statements are required. Lambda expressions and lambda statements are both sometimes referred to by the shorter catch-all name lambda.

Making a statement lambda is simple enough. Replace the expression body with a block body:

```
Count(numbers, n => { return n % 2 == 0; });
```