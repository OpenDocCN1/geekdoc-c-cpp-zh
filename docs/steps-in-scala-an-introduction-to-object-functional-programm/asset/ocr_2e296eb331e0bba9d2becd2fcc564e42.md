```
result.real = (this->real + c.real);
result.imag = (this->imag + c.imag);
return result;
}
```

with the corresponding definition in Scala (see also Figure 1.1 on page 11):

```
def + (another: Complex) =
    new Complex(Re + another.re, Im + another.im)
```

Since we have already presented a complete example of operator overloading, we will use this example to describe the various aspects of operator overloading in Scala. First of all, let us repeat that operators are methods. In particular, the expression `3+4` is syntactic sugar for the expression `(3).+(4)`. Thus, when a binary operator is overloaded, it is like defining a function that takes one argument. This argument corresponds to its right operand while its left operand is an instance of the class in which this operator is overloaded. Naturally, things exchange roles when a right-associative binary operator is overloaded. When a unary operator `@` has to be overloaded, then it should be redefined as a function whose name is `unary_@`. For example, here is how one could redefine the unary minus operator:

```
def unary_- = new Complex(-Re, -Im)
```

**Exercise 3.9** Overload the operator `-` so that it computes the complex conjugate of a complex number (i.e., given a complex number `a + bi`, its conjugate is the number `a - bi`).

In mathematics, quaternions are a sort of hypercomplex numbers that extend complex numbers and their arithmetic. Briefly, a quaternion is a number `a + bi + cj + dk`, where `i^2 = j^2 = k^2 = ijk = -1`. Obviously, a class defining quaternions must first extend a class that defines complex numbers and second it must overload the various operators. Note that in Scala one can overload operators in any subclass of a class or to its superclass.

**Exercise 3.10** Define a class `Quaternion` that overloads the following operators: `+`, binary `-`, `*`, and `/`.

# 3.6.3 Implicit conversion: a form of coercion

In general, a real number, and for that matter an integer number, is a complex number whose imaginary part is equal to zero. Thus, an expression of the form