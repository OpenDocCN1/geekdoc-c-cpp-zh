
## 10.1.3 GENERAL THOUGHTS ON PARALLELISM

In the rest of this tutorial we will use various types of parallelism to explore coding the Game of Life. We start with data parallelism, based on the observation that each point in a Life board undergoes the same computation. Then we go on to task parallelism, which is necessary when we start looking at distributed memory programming on large clusters. But first we start with some basic thoughts on parallelism.

If you are familiar with programming, you will have read the above code fragments and agreed that this is a good way to solve the problem. You do one time step after another, and at each time step you compute a new version of the board, one line after another.

Most programming languages are very explicit about loop constructs: one iteration is done, and then the next, and the next, and so on. This works fine if you have just one processor. However, if you have some form of parallelism, meaning that there is more than one processing unit, you have to figure out which things really have to be done in sequence, and where the sequence is more an artifact of the programming language.

And by the way, you have to think about this yourself. In a distant past it was thought that programmers could write ordinary code, and the compiler would figure out parallelism. This has long proved impossible except in limited cases, so programmers these days accept that parallel code will look differently from sequential code, sometimes very much so.

So let us start looking at Life from a point of analyzing the parallelism. The Life program above used three levels of loops: one for the time steps, and two for the rows and columns of the board. While this is a correct way of programming Life, such explicit sequencing of loop iterations is not strictly necessary for solving the Game of Life problem. For instance, all the cells in the new board are the result of independent computations, and so they can be executed in any order, or indeed simultaneously.

You can view parallel programming as the problem of how to tell multiple processors that they can do certain things simultaneously, and other things only in sequence.

## 10.2 PARALLEL VARIANTS

We will now discuss various specific parallel realizations of Life.

## 10.2.1 DATA PARALLELISM

In the sequential reference code for Life we updated the whole board in its entirety before we proceeded to the next step. That is, we did the time steps sequentially. We also observed that, in each time step, all cells can be updated independently, and therefore in parallel. If parallelism comes in such small chunks, we call it data parallelism or fine-grained parallelism: the parallelism comes from having lots of data points that are all treated identically. This is illustrated in Figure 10.1.

![](img/3a2b81c338fc85031426a5c50f88eb20_307_0.png)

FIGURE 10.1 Illustration of data parallelism: all points of the board get the same update treatment.

The fine-grained data parallel model of computing is known as single instruction, multiple data (SIMD): the same instruction is performed on multiple data elements. An actual computer will, of course, not have an instruction for computing a Life cell update. Rather, its instructions are things such as additions and multiplications. Thus, you may need to restructure your code a little for SIMD execution.

A parallel computer that is designed for doing lots of identical operations (on different data elements, of course) has certain advantages. For instance, there needs to be only one central instruction decoding unit that tells the processors what to do, so the design of the individual processors can be much simpler. This means that the processors can be smaller, more power efficient, and easier to manufacture.

In the 1980s and 1990s, SIMD computers existed, such as the MasPar and the Connection Machine. They were sometimes called array processors since they could operate on an array of data simultaneously, up to 2^16 elements. These days, SIMD still exists, but in slightly different guises and on much smaller scale; we will now explore what SIMD parallelism looks like in current architectures.

### Vector instructions

Modern processors have embraced the SIMD concept in an attempt to gain performance without complicating the processor design too much. Instead of operating on a single pair of inputs, you would load two or more pairs of operands, and execute multiple identical operations simultaneously.

Vector instructions constitute SIMD parallelism on a much smaller scale than the old array processors. For instance, Intel processors have had Streaming SIMD Extensions (SSE) instructions for quite some time; these are described as “two-wide” since they work on two sets of (double precision floating point) operands. The current generation of Intel vector instructions is called Advanced Vector Extensions (AVX), and they can be up to “eight-wide”: see Figure 10.2 for an illustration of four-wide instructions. Since with these instructions you can do four or eight operations per clock cycle, it becomes important to write your code such that the processor can actually use all that available parallelism.

![](img/3a2b81c338fc85031426a5c50f88eb20_308_0.png)

FIGURE 10.2 Four-wide vector instructions work on four operand pairs at the same time.

Now suppose that you are coding the Game of Life, which is SIMD in nature, and you want to make sure that it is executed with these vector instructions.
First of all the code needs to have the right structure. The original code does not have a lot of parallelism in the inner loop, where it can be exploited with vector instructions.

```
for i in [0:N):
    for j in [0:N):
        count = 0
        for ii in [-1,0,+1]:
            for jj in [-1,0,+1]:
                if ii!=0 and jj!=0:
                    count += board[i+ii,j+jj]
```

Instead, we have to exchange loops as

```
for i in [0:N):
    for j in [0:N):
        count[j] = 0
        for ii in [-1,0,+1]:
            for jj in [-1,0,+1]:
                if ii!=0 and jj!=0:
                    for j in [0:N):
                        count[j] += board[i+ii,j+jj]
```

Note that the count variable now has become an array. This is one of the reasons that compilers are unable to make this transformation.
Regular programming languages have no way of saying “do the following operation with vector instructions.” That leaves you with two options:

- 1. You can start coding in assembly language, or you can use your compiler’s facility for using “in-line assembly.”
- 2. You can hope that the compiler understands your code enough to generate the vector instructions for you.

The first option is no fun, and is beyond the capabilities of most programmers, so you will probably rely on the compiler.

Compilers are quite smart, but they cannot read your mind. If your code is too sophisticated, they may not figure out that vector instructions can be used. On the other hand, you can sometimes help the compiler. For instance, the operation

```
for i in [0:N]:
    count[i,j] += board[i,j+1]
```

can be written as

```
for ii in [0:N/2]:
    i = 2*ii
    count[i,j] += board[i,j+1]
    count[i+1,j] += board[i+1,j+1]
```

Here we perform the number of iterations, but each new iteration comprises two old ones. In this version the compiler will have no trouble concluding that there are two operations that can be done simultaneously. This transformation of a loop is called loop unrolling, in this case, unrolling by 2.

Exercise 3. The second code is not actually equivalent to the first. (Hint: consider the case that N is odd.) How can you repair that code? One way of repairing this code is to add a few lines of “cleanup code” after the unrolled loop. Give the pseudocode for this.
Now consider the case of unrolling by 4. What does the unrolled code look like now? Think carefully about the cleanup code.

### Vector pipelining

In the previous section you saw that modern CPUs can deal with applying the same operation to a sequence of data elements. In the case of vector instructions (above), or in the case of graphics processing units (GPUs; next section), these identical operations are actually done simultaneously. In this section we will look at pipelining, which is a different way of dealing with identical instructions.

Imagine a car being put together on an assembly line: As the frame comes down the line one worker puts on the wheels, another puts on the doors, another puts on the steering wheel, etc. Thus, the final product, a car, is gradually being constructed; since more than one car is being worked on simultaneously, this is a form of parallelism. And while it is possible for one worker to go through all these steps until the car is finished, it is more efficient to let each worker specialize in just one of the partial assembly operations.

We can have a similar story for computations in a CPU. Let us say we are dealing with floating point numbers of the form $a.b \times 10^x$. Now if we add $5.8 \times 10^1$ and $3.2 \times 10^2$, we

- 1. first bring them to the same power of ten: $0.58 \times 10^2 + 3.2 \times 10^2$,
- 2. do the addition: $3.88 \times 10^2$,
- 3. round to get rid of that last decimal place: $3.9 \times 10^2$.
