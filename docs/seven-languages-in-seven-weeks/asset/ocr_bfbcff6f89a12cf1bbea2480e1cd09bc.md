# Expressions and Conditions

Now we're going to move through some basic syntax quickly and strictly by example. Here are a few Scala true/false expressions:

```
scala> 5 < 6
res27: Boolean = true
```

```
scala> 5 <= 6
res28: Boolean = true
```

```
scala> 5 <= 2
res29: Boolean = false
```

```
scala> 5 >= 2
res30: Boolean = true
```

```
scala> 5 != 2
res31: Boolean = true
```

There's nothing too interesting going on there. This is the C-style syntax that you're familiar with from several of the languages we've talked about so far. Let's use an expression in an if statement:

```
scala> val a = 1
a: Int = 1
```

```
scala> val b = 2
b: Int = 2
```

```
scala> if ( b < a ) {
|   println("true")
| } else {
|   println("false")
| }
false
```

We assign a couple of variables and compare them in an if/else statement. Take a closer look at the variable assignment. First, notice that you didn't specify a type. Unlike Ruby, Scala binds types at compile time. But unlike Java, Scala can infer the type, so you don't have to type val a : Int = 1, though you can if you want.

Next, notice that these Scala variable declarations start with the val keyword. You can also use the var keyword. val is immutable; var is not. We'll talk more about this later.

In Ruby, 0 evaluated to true. In C, 0 was false. In both languages, nil evaluated to false. Let's see how Scala handles them: