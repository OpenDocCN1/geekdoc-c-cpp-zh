```
public:
    Matrix(const MVmul\Vadd& m)             // initialize by result of m
    {
        // allocate elements, etc.
        mul\_add\_and\_assign(this, &m.m, &m.v, &m.v2);
    }

    Matrix& operator=(const MVmul\Vadd& m)   // assign the result of m to *this
    {
        mul\_add\_and\_assign(this, &m.m, &m.v, &m.v2);
        return *this;
    }
    // ...
};
```

Now `U=m·V+W` is automatically expanded to
`U.operator=(MVmul\Vadd(MVmul(M, V), W))`
which because of inlining resolves to the desired simple call
`mul\_add\_and\_assign(&U, &M, &V, &W)`

Clearly, this eliminates the copying and the temporaries. In addition, we might write `mul\_add\_assign()` in an optimized fashion. However, if we just wrote it in a fairly simple and unoptimized fashion, it would still be in a form that offered great opportunities to an optimizer.

The importance of this technique is that most really time-critical vector and matrix computations are done using a few relatively simple syntactic forms. Typically, there is no real gain in optimizing expressions of half a dozen operators. For that we typically want to write a function anyway.

This technique is based on the idea of using compile-time analysis and closure objects to transfer evaluation of a subexpression into an object representing a composite operation. It can be applied to a variety of problems with the common attribute that several critical pieces of information need to be gathered into one function before evaluation can take place. I refer to the objects generated to defer evaluation as composition closure objects, or simply compositors.

If this composition technique is used to delay execution of all operations, it is referred to as expression templates [Vandevoorde, 2002] [Velthuijzen, 1995]. Expression templates systematically use function objects to represent expressions as abstract syntax trees (ASTs).

# 29.6 Advice

+   1. List basic use cases; §29.1.1.
+   2. Always provide input and output operations to simplify simple testing (e.g., unit testing); §29.1.1.
+   3. Carefully list the properties a program, class, or library ideally should have; §29.1.2.
+   4. List the properties of a program, class, or library that are considered beyond the scope of the project; §29.1.2.