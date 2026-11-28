
```cpp
result.real = (this->real + c.real);
result.imag = (this->imag + c.imag);
return result;
}
```

with the corresponding definition in Scala (see also Figure 1.1 on page 11):

```scala
def + (another: Complex) =
    new Complex(Re + another.re, Im + another.im)
```

Since we have already presented a complete example of operator overloading, we will use this example to describe the various aspects of operator overloading in Scala. First of all, let us repeat that operators are methods. In particular, the expression `3+4` is syntactic sugar for the expression `(3).+(4)`. Thus, when a binary operator is overloaded, it is like defining a function that takes one argument. This argument corresponds to its right operand while its left operand is an instance of the class in which this operator is overloaded. Naturally, things exchange roles when a right-associative binary operator is overloaded. When a unary operator `@` has to be overloaded, then it should be redefined as a function whose name is `unary_@`. For example, here is how one could redefine the unary minus operator:

```scala
def unary_- = new Complex(-Re, -Im)
```

**Exercise 3.9** Overload the operator `-` so that it computes the complex conjugate of a complex number (i.e., given a complex number `a + bi`, its conjugate is the number `a - bi`).

In mathematics, quaternions are a sort of hypercomplex numbers that extend complex numbers and their arithmetic. Briefly, a quaternion is a number `a + bi + cj + dk`, where `i^2 = j^2 = k^2 = ijk = -1`. Obviously, a class defining quaternions must first extend a class that defines complex numbers and second it must overload the various operators. Note that in Scala one can overload operators in any subclass of a class or to its superclass.

**Exercise 3.10** Define a class `Quaternion` that overloads the following operators: `+`, binary `-`, `*`, and `/`.

## 3.6.3 Implicit conversion: a form of coercion

In general, a real number, and for that matter an integer number, is a complex number whose imaginary part is equal to zero. Thus, an expression of the form 4+b where b is an instance of class Complex will cause the language interpreter to complain about a type mismatch error. This problem can be solved with implicit type conversions.

A function that performs an implicit conversion is a map by which elements of one type are mapped to elements of another type. For example, it is possible to map integer and real numbers to strings in an obvious way. A Scala function that is designed to perform such a mapping must be prefixed by the implicit keyword. For example, the following function transforms integers to complex numbers:

```scala
implicit def DoubleToComplex(d: Double) = Complex(d)(0)
```

Whenever the user specifies an operation between a Double and a Complex, the language processor will perform an implicit transformation of the Double to a Complex whose imaginary part is equal to zero. An interesting question is what should happen when one attempts to multiply a complex number by an integer. The answer is that Scala will complain since the language processor does not know how to handle the multiplication of any complex number by any integer number. The simplest solution to this problem is to add one more implicit value converter:

```scala
implicit def intToComplex(i: Int) = Complex(int.toDouble) _
```

One may wonder how the language processor knows which type transformer to apply. A naive answer would be that it checks the name of each value converter. However, the names of the implicit conversion functions have been chosen so as to reflect the functionality of these functions and there is nothing special about them. So how does the language processor choose the proper converter? The answer is simple: it checks the type of all functions that have been declared as implicit and chooses the one that matches a particular case.

In the example that we study, the implicit function definitions appear outside the class definition but are part of a file that can be fed to the language interpreter. In general, the best place to define these implicit definitions is the companion object. For instance, here is how we could declare two implicit type converters:

```scala
object Complex {
def apply(re: Double)(im: Double) = new Complex(re, im)
implicit def doubleToComplex(d: Double) = Complex(d) _
implicit def intToComplex(int: Int) =
Complex(int.toDouble) _
}
```

Now, if one includes the revised code of class Complex in a file and appends a command like the following

```scala
println((5 + 3.0*i) * (3 - 4*i) + (3 + 5*i))
```

the language processor will complain that overloaded method value * with alternatives (Double)Double <and>...cannot be applied to (this.type). This is really strange because we have already specified what to do when an integer must be multiplied by a complex number. The solution is to bring the definition into scope via an import command, though it is actually in scope. Thus, by adding the command

```scala
import Complex._
```

into our source file and then by feeding the resulting file to Scala, we will get:

30.0+6.0i

### Exercise 3.11 The output we get is not aesthetically correct. Rework method toString to remedy this problem.

One should avoid defining two or more implicit value converters that perform the same conversion. If by mistake one has defined two value converters, then the language will complain that implicit conversions are not applicable because they are ambiguous. Last but certainly not least, one must note that value conversions are applied only if they are necessary. In other words, the expression 4+3 is a valid Scala expression, so there is no reason to convert the two integers to complex numbers. Nevertheless, the value converters are called in all instances where they are needed, such as the following command:

```scala
var a : Complex = 15
```

Implicit function parameters are parameters that are implicitly inserted in argument lists. The trick to defining implicit parameters is to make a function definition as if it is a special function. For instance, here is a function that may have an implicit parameter:

```scala
implicit def Sum(a : Long)(implicit b : Long) = a+b
```

Once we have defined a function with an implicit parameter, we need to specify the implicit value of this parameter. Here is how this can be done:

```scala
implicit val B : Long = 4
```

Note that the name used in this definition can be anything and so it may seem as if it is completely irrelevant. Now that we have defined our function and the value of its implicit parameter, let us use it. The following two examples show how this can be done:

```scala
println(Sum(4))
println(Sum(5) (9))
```

If we want to have more than one implicit parameter, then we have to declare them in a similar way and make sure they all have different type. Otherwise, the language processor will complain about ambiguous implicit values. Here is an example of a function with three implicit parameters:

```scala
implicit def IMP(a: Int)(implicit b: Int,
c : Float, d : Double) = a+b+c+d
```

Obviously, it is now necessary to define the value of the three implicit parameters:

```scala
implicit val imp3 = 5
implicit val imp4 : Float = 6.0f
implicit val imp5 : Double = 7.0
```

When using this function, we can either specify all four arguments or just the first one as shown in the example,

```scala
x = IMP(0) + IMP(1) (2,2,2)
```

As a more realistic example, here is how one could modify the definition of the companion object of class Complex:

```scala
object Complex{
def apply(re : Double)(implicit im : Double) =
new Complex(re, im)
implicit val imzero : Double = 0.0
implicit def doubleToComplex(d : Double) = Complex(d)
implicit def intToComplex(int : Int) =
Complex(int.toDouble)
}
```

## 3.6.4 Parametric polymorphism

Let us start with a simple problem: how to write down a Scala function that takes a list and returns its last element. A possible solution to this problem is the function definition that follows:

```scala
class EmptyList extends Exception
def last(l : List[Int]) : Int =
```
