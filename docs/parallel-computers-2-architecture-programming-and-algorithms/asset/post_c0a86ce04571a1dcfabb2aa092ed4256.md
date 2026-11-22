
```
x(* 2 3) -> {+ 6}.
```

More interestingly

```
x => + => {+ +}
```

which is a vector of + functions. When this object is applied to two vectors, the effect of applying it is to perform an elementwise composition of the values of the vectors. In FORTRAN 8X, this notation is implicit, as the operators have been overloaded, to represent both scalar and parallel operations, depending on context. Thus

```
(x + '{a 1 -> b 3} '{a 2 -> b 4}) => {a 3 -> b 7}
```

and

```
(xCONS '{a 1 -> b 3} '{a 2 -> b 4}) =>
{a -> (1.2) -> b -> (3.4)}.
```

In order to use the algebraic properties of the alpha notation, Hillis introduces its inverse operator, which cancels the effect of the application of alpha. This is useful if alpha is a factor of most items of an expression. For example

```
x(+ ab) ≡ (x xa xb)
```

but if a or b evaluated to a vector, then the use of '•' would cancel the application of x. Thus, if a were a vector,

```
x(+ •ab) ≡ (x +azb).
```

Thus x is a parallel operator and • its inverse, or a way of marking already parallel objects, in an expression to be evaluated in parallel.

### (iii) Beta reduction

The beta operator is similar to the APL reduction operator described above. When applied to an expression involving a binary operator and a single vector, it has the effect of modifying that operator to one that performs a reduction operation over that vector by applying the operation between each value of that vector. For example

```
(β + '{a 1 -> b 3}) => 4.
```

The combined use of alpha and this use of the beta notation in CMLISP provides a very powerful tool for constructing all manner of functions. A number of function definitions which make use of this combination of operators are given below. In these examples alpha provides broadcast and allows all manner of associative operations, and beta gives reduction, a powerful set manipulation operation.

```
(DEFUN All—Same (x)(y)(β AND (α = x y))).
```

This can be read, define a function called ‘All—Same’, with parameters x and y (vectors), which is defined as the beta reduction using logical AND of the vector result the elementwise operation of equality between the parameters x and y. Only if all values of the vectors x and y are equal will the function return a value TRUE. A similar function, but which uses the logical operator, OR, is defined below. This would detect an equality between any two values with the same index.

```
(DEFUN One—Same (x y)(β OR (α = x y))).
```

The next example illustrates the use of the dot operator. In fact the definition differs only in the use of this symbol, applied to one of the parameters, and the factorisation of the operator α. The function Is—In behaves quite differently, however. It detects whether the item y is in the set of values defined by the vector x. The equality is now defined to be between the item y and the values of x. Alpha and dot are used to provide a consistent vector expression. This is a combination of associative and reduction operators:

```
(DEFUN Is—In (x y)(β AND (α = * x y))).
```

A final example defines the vector length, by summing a value of one, over every index of the vector parameter. This is achieved by the device of defining a function ‘Second—One’, which returns its second parameter. The use of this function within an alpha expression, using the dotted vector parameter x as the first parameter to the function, effectively produces a vector of ones, of the same size as x:

```
(DEFUN Vector—Length (x)(β + α (Second—One x 1)))
```

```
(DEFUN Second—One (x y)(y))
```

The use of beta as described in the examples above is only a special case of a more generalised function. In its most general form, β takes two vectors as arguments. It returns a third vector, which is created from the values of the first vector and the indices of the second vector. This is illustrated in the example below:

```
(β [‘1 4 9’][‘A B C’]=>[‘A 1 B 4 C 9’]).
```

In fact this can be viewed as a routing operation, for it sends the values of the first vector to the indices specified by the second vector. For example, in a packet-routing network, the operation performed at each processor would be to emit a packet into the network, whose data was its value from the first sector, and whose address was its value from the second sector. Of course the resulting vector, defined by the arrival of those messages, is undefined if the second sector contains replicated values. In CMLISP this condition is regarded as an error. However, if β is used in conjunction with another operator, this specifies a reduction operation to be performed on any clashes of index (address). So whereas

```
(β'[1 4 9 16]'[A B A B]) => error
```

it is found that

```
(β'+[1 4 9 16]'[A B A B]) => {A→10 B→20}.
```

The special case described above, with only a single vector argument, assumes the second argument to be the constant vector, so that all values of the first vector are reduced by the qualifying operator. The implementation will define which index, or processor number, the reduction is performed to. In a simd machine, this is naturally the control sequencer.

## 4.4 PROCESS PARALLELISM

### 4.4.1 Introduction

As introduced in the previous section, there are two fundamental techniques available to explicitly express parallelism; structure parallelism and process parallelism. The previous section also described various implementations of the first of these, structure parallelism. However, CMLISP, and even APL, both provide mechanisms which treat operators as the basic values of the parallel data structure. We could, of course, imagine whole programs as being the components of the parallel structure, in which case we have a description of process parallelism. To reiterate then, the distinction is one of granularity, for structure parallelism was defined above as the granularity of a single operation over every element of a data structure. Process parallelism, however, requires distributed sequences of operations.

The underlying computational model and the manner in which load is balanced across a system is also very different between these two approaches. As has been shown in the previous section, in structure parallelism one can consider the processors to be associated one per data structure element, with activated data being mapped onto the available processors in order to balance the load. Thus, load sharing is achieved through data structure element redistribution. In process parallelism, however, the process is virtualised and load balancing occurs by the distribution of processes across the processors. The unit of distribution is the code, and of course its associated data and state. The virtualisation in this case involves maintaining a number of instruction streams on single processor.

Because each process involves a considerable overhead in terms of establishing an instruction stream, there is a penalty in implementing a high degree of concurrency, using process parallelism. To some extent, the transputer and OCCAM is the first system to reduce this overhead to a manageable level. The penalty paid is a static process structure, established at compile time. Dynamic process creation and deletion, while being more flexible, will necessarily incur a greater overhead for concurrency and will therefore require a coarser granularity for efficiency. This is one of the major problems that is being tackled by researchers in declarative systems—that of controlling the grain size of the processors being created.

Historically, process parallelism has evolved to exploit the non-deterministic sharing of the resources of a single processor and not from the need to exploit concurrent hardware. This sharing allowed the CPU, then the single most expensive resource in a main-frame, to be effectively utilised. For when a program had to wait on a slow input or output device, the ‘wasted’ CPU cycles could then be used by another program.

Four fundamentals are required for any process-oriented language: a method of initiating and terminating concurrent tasks (for example, the fork and join procedures in UNIX); a means of communicating between concurrent tasks, either implemented as a message-passing system or by shared memory; a means of synchronising tasks, so that they can share a common time reference, however vague; and finally a means of determining choice, or non-determinism. In many languages more than one of these requirements may be merged into a single construct or underlying implementation. For example, the choice of shared memory provides both communication and non-determinism, for it allows information written by one task to be read from another. Moreover, if more than one task has write access to a given location, then a reading task cannot know, without further information, which was the writing task.

Another difference between these two techniques is that whereas the use of structure parallelism results in very concise code, which is easier to understand and debug than sequential code, the use of process parallelism creates more pitfalls for the unwary programmer, such as deadlock, which is where two or more processes are in a state such that each is waiting for an event or communication from one of the other processes. The simplest situation is where two processes wish to communicate with each other, but both are programmed to read from the other before writing; they will both
