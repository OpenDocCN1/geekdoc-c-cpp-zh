```
def *(other: Expr) = BinOp("*", this, other)
def /(other: Expr) = BinOp("/", this, other)
def unary_-() = UnOp("-", this)
def unary_+() = this
}
```

In addition, we need to redefine class Chi – it is completely unnatural to type Chi. A better solution is the following singleton object:

```
case object χ extends Expr
```

Now the following code snippet

```
var y = χ + χ
println(y)
```

will print the expression BinOp(+,χ,χ) on our computer screen. However, the code snippet

```
var x = χ + 2
println(x)
```

will make Scala complain that there is a type mismatch; found : Int(2), required: this.Expr. Clearly, we have not instructed Scala how to mix χs with numbers. As expected, an implicit conversion (see Section 3.6.3) will do the job:

```
implicit def IntToExpr(i: Int) = Num(i)
```

Now the previous code will print the string BinOp(+,χ,Num(2.0)) on our computer screen.

Similarly, we need to define singleton objects like the following one for all functions that our system is supposed to understand:

```
case object sin(override val arg: Expr) extends
    Fun("sin", arg)
```

Note the override val modifiers for the argument, needed to define the singleton correctly.

# 13.5 Basic operations

# 13.5.1 Finding the derivative of a function

Finding the derivative of a function in most cases is a straightforward task. Nevertheless, there are few cases like (sin x)^cos x where the way to go is not that obvious. In calculus, if f is a function of one variable, say x, then df/dx denotes its derivative. Table 13.1 shows how one can find the derivative of some basic functions and some