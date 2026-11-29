So now we can apply the assembly line principle to arithmetic: we can let the processor do each piece in sequence, but a long time ago it was recognized that operations can be split up like that, letting the suboperations take place in different parts of the processor. The processor can now work on multiple operations at the same time: we start the first operation, and while it is under way we can start a second one, etc. In the context of computer arithmetic, we call this assembly line the *pipeline*.

If the pipeline has four stages, after the pipeline has been filled, there will be four operations partially completed at any time. Thus, the pipeline operation is roughly equivalent to, in this example, a fourfold parallelism. You would hope that this corresponds to a fourfold speedup; the following exercise lets you analyze this precisely.

*Exercise 4.* Assume that all the suboperations take the same amount of time $t$. If there are $s$ suboperations (and assume $s > 1$), how much time does it take for one full calculation? And how much time does it take for two full calculations? Recognize that the time for two operations is less than twice the time for a single operation, since the second is started while the first is still in progress.

How much time does it take to do $n$ operations? How much time would $n$ operations take if the processor were not pipelined? What is the asymptotic improvement in speed of a pipelined processor over a nonpipelined one?

Around the 1970s the definition of a supercomputer was as follows: a machine with a single processor that can do floating point operations several times faster than other processors, as long as these operations are delivered as a stream of identical operations. This type of supercomputer essentially died out in the 1990s, but by that time microprocessors had become so sophisticated that they started to include pipelined arithmetic. So the idea of pipelining lives on.

Pipelining has similarities with array operations as described above: they both apply to sequences of identical operations, and they both apply the same operation to all operands. Because of this, pipelining is sometimes also considered SIMD.

# GPUs

Graphics has always been an important application of computers, since everyone likes to look at pictures. With computer games, the demand for very fast generation of graphics has become even bigger. Since graphics processing is often relatively simple and structured, with, for instance, the same blur operation executed on each pixel, or the same rendering for each polygon, people have made specialized processors for doing just graphics. These can be cheaper than regular processors, since they only have to do graphics-type operations, and they take the load off the main CPU of your computer.

Wait. Did we just say “the same operation on each pixel/polygon”? That sounds a lot like SIMD, and in fact it is something very close to it.

Starting from the realization that graphics processing has a lot in common with traditional parallelism, people have tried to use GPUs for SIMD-type numerical computations. Doing so was cumbersome, until NVIDIA came out with the *Compute*