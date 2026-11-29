
The **random_matrix()** and **random_vector()** are simple uses of random numbers and are left as simple exercises for the reader.

## 29.5.4 Fused Operations

In addition to providing efficient primitive operations, a general matrix class must handle three related problems to satisfy performance-conscious users:

- [1] The number of temporaries must be minimized.
- [2] Copying of matrices must be minimized.
- [3] Multiple loops over the same data in composite operations must be minimized.

Consider **U=M*V+W**, where **U**, **V**, and **W** are vectors (**Matrix<T,1>**) and **M** is a **Matrix<T,2>**. A naive implementation introduces temporary vectors for **M*V** and **M*V+W** and copies the results of **M*V** and **M*V+W**. A smart implementation calls a function **mul_add_and_assign(&U,&M,&V,&W)** that introduces no temporaries, copies no vectors, and touches each element of the matrices the minimum number of times.

The move constructor helps: the temporary used for **M*V** is used for (**M*V)+W**. If we had written **Matrix<double,1> U=M*V+W**;

we would have eliminated all element copies: the elements allocated in the local variable in **M*V** are the ones ending up in **U**.

That leaves the problem of merging the loops: loop fusion. This degree of optimization is rarely necessary for more than a few kinds of expressions, so a simple solution to efficiency problems is to provide functions such as mul_add_and_assign() and let the user call those where it matters.

However, it is possible to design a Matrix so that such optimizations are applied automatically for expressions of the right form. That is, we can treat U=M*V+W as a use of a single operator with four operands. The basic technique was demonstrated for ostream manipulators (§38.4.5.2). In general, it can be used to make a combination of n binary operators act like an (n+1)-ary operator. Handling U=M*V+W requires the introduction of two auxiliary classes. However, the technique can result in impressive speedups (say, 30 times) on some systems by enabling more powerful optimization techniques. First, for simplicity, let us restrict ourselves to two-dimensional matrices of double-precision floating-point numbers:

```cpp
using Mat2d = Matrix<double,2>;
```

```cpp
using Vec = Matrix<double,1>;
```

We define the result of multiplying a Mat2d by a Vec:

```cpp
struct MVmul {
    const Mat2d& m;
    const Vec& v;
    MVmul(const Mat2d& mm, const Vec& vv) : m{mm}, v{vv} { }
    operator Vec(); // evaluate and return result
};

inline MVmul operator*(const Mat2d& mm, const Vec& vv)
{
    return MVmul(mm, vv);
}
```

This “multiplication” should replace the one from §29.3 and does nothing except store references to its operands; the evaluation of M*V is deferred. The object produced by * is closely related to what is called a closure in many technical communities. Similarly, we can deal with what happens if we add a Vec:

```cpp
struct MVmulVadd {
    const Mat2d& m;
    const Vec& v;
    const Vec& v2;
    MVmulVadd(const MVmul& mv, const Vec& vv) : m(mv.m), v(mv.v), v2(vv) {}
    operator Vec(); // evaluate and return result
};

inline MVmulVadd operator+(const MVmul& mv, const Vec& vv)
{
    return MVmulVadd(mv, vv);
}
```

This defers the evaluation of **M\*V+W**. We now have to ensure that it all gets evaluated using a good algorithm when it is assigned to a **Vec:**

```cpp
template<>
class Matrix<double,1> {
    // specialization (just for this example)
    // ...
public:
    Matrix(const MVmulVadd& m)
    // initialize by result of m
    {
        // allocate elements, etc.
        mul_add_and_assign(this, &m.m, &m.v, &m.v2);
    }

    Matrix& operator=(const MVmulVadd& m)
    // assign the result of m to *this
    {
        mul_add_and_assign(this, &m.m, &m.v, &m.v2);
        return *this;
    }

    // ...
};
```

Now U=M*V+W is automatically expanded to
**U.operator=**(MVmulVadd(MVmul(M,V),W))
which because of inlining resolves to the desired simple call
**mul_add_and_assign**(&U,&M,&V,&W)
Clearly, this eliminates the copying and the temporaries.
In addition, we might write

**mul_add_and_assign**() in an optimized fashion. However, if we just wrote it in a fairly simple and unoptimized fashion, it would still be in a form that offered great opportunities to an optimizer.

The importance of this technique is that most really time-critical vector and matrix computations are done using a few relatively simple syntactic forms. Typically, there is no real gain in optimizing expressions of half a dozen operators. For that we typically want to write a function anyway.

This technique is based on the idea of using compile-time analysis and closure objects to transfer evaluation of a subexpression into an object representing a composite operation. It can be applied to a variety of problems with the common attribute that several pieces of information need to be gathered into one function before evaluation can take place. I refer to the objects generated to defer evaluation as *composition closure objects*, or simply *compositors*.

If this composition technique is used to delay execution of all operations, it is referred to as *expression templates* [Vandevorde,2002] [Veldhuizen,1995]. Expression templates systematically use function objects to represent expressions as abstract syntax trees (ASTs).

## 29.6 Advice

- [1] List basic use cases; §29.1.1.
- [2] Always provide input and output operations to simplify simple testing (e.g., unit testing); §29.1.1.
- [3] Carefully list the properties a program, class, or library ideally should have; §29.1.2.
- [4] List the properties of a program, class, or library that are considered beyond the scope of the project; §29.1.2.
- [5] When designing a container template, carefully consider the requirements on the element type; §29.1.2.
- [6] Consider how the design might accommodate run-time checking (e.g., for debugging); §29.1.2.
- [7] If possible, design a class to mimic existing professional notation and semantics; §29.1.2.
- [8] Make sure that the design does not leak resources (e.g., have a unique owner for each resource and use RAII); §29.2.
- [9] Consider how a class can be constructed and copied; §29.1.1.
- [10] Provide complete, flexible, efficient, and semantically meaningful access to elements; §29.2.2, §29.3.
- [11] Place implementation details in their own _impl namespace; §29.4.
- [12] Provide common operations that do not require direct access to the representation as helper functions; §29.3.2, §29.3.3.
- [13] For fast access, keep data compact and use accessor objects to provide necessary nontrivial access operations; §29.4.1, §29.4.2, §29.4.3.
- [14] The structure of data can often be expressed as nested initializer lists; §29.4.4.
- [15] When dealing with numbers, always consider “end cases,” such as zero and “many”; §29.4.6.
- [16] In addition to unit testing and testing that the code meets its requirements, test the design through examples of real use; §29.5.
- [17] Consider how the design might accommodate unusually stringent performance requirements; §29.5.4

## Part IV The Standard Library.

This part describes the C++ standard library. The aim is to provide an understanding of how to use the library, to demonstrate generally useful design and programming techniques, and to show how to extend the library in the ways in which it was intended to be extended.

### Chapters

- 30 Standard-Library Overview
- 31 STL Containers
- 32 STL Algorithms
- 33 STL Iterators
- 34 Memory and Resources
- 35 Utilities
- 36 Strings
- 37 Regular Expressions
- 38 I/O Streams
- 39 Locales
- 40 Numerics
- 41 Concurrency
- 42 Threads and Tasks
- 43 The C Standard Library
- 44 Compatibility

> “... I am just now beginning to discover the difficulty of expressing one's ideas on paper. As long as it consists solely of description it is pretty easy; but where reasoning comes into play, to make a proper connection, a clearness & a moderate fluency, is to me, as I have said, a difficulty of which I had no idea ...”
>
> – Charles Darwin
