# Short-Circuit Operators

One other significant factor about the Boolean && and || operators is that they are short-circuit operators. This means that if the value they will give is known after the first argument is evaluated, the second argument will not be evaluated. For && this happens if the first argument is false because no matter what the second argument is, the final value will be false. Similarly, if the first argument of || is true, the final value will be true so there is no point spending time to evaluate the second argument. This will be significant to us later on when we get to expressions that can cause errors. The only thing we could do now that would cause an error is to divide by zero. We can use that to demonstrate how short circuiting can prevent an error and that the ` operator is not short circuited.

```
scala> val n=0
n: Int = 0

scala> 4/n
java.lang.ArithmeticException: / by zero
	at .<init>(<console>:7)
	at .<init>(<console>)
	at RequestResult$.<init>(<console>:9)
	at RequestResult$.<clinit>(<console>)
	at RequestResult$scala_repl_result(<console>)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun...
```

```
scala> n!=0 && 4/n==6
res3: Boolean = false
```

```
scala> n==0 || 4/n==6
res4: Boolean = true
```

```
scala> n==0 ~ 4/n==6
java.lang.ArithmeticException: / by zero
	at .<init>(<console>:7)
	at .<init>(<console>)
	at RequestResult$.<init>(<console>:9)
	at RequestResult$.<clinit>(<console>)
	at RequestResult$scala_repl_result(<console>)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun...
```

# 4.5 Bigger Expressions

So far all of our expressions have been fairly small. Other factors can come into play when they get large. One factor that becomes significant is precedence. This is the order in