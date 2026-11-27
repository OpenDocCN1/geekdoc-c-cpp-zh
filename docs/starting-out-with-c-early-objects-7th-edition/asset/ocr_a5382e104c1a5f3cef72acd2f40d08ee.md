solved using an algorithm. Such a problem is a collection of instances, with each instance specified by input data given in some prescribed format. For example, if the problem P is to sort an array of integers, then an instance of P is just a specific integer array to be sorted. The size of an instance is the number of elements needed to hold the input data. The input size is usually given as a number that allows us to infer the total number of bits occupied by the input data. If the number of bits occupied by each entry of the array is fixed, say at 64 bits, then the length of the array is a good measure of input size. In contrast, if the size of each array element can vary and input size if the size of array elements can vary and there is no fixed upper bound on the size of these elements.

A step executed by an algorithm is a basic step (also called a basic operation) if the algorithm can execute the step in time bounded by a constant regardless of the size of the input. In sorting an array of integers, the step

Swap the elements in positions k and k+1

is basic because the time required to swap two array elements remains constant even if the length of the array increases. In contrast, a step such as

Find the largest element of the array

is not basic because the time required to complete the step depends on the length of the array. Intuitively, a basic step is one that could conceivably be built into the hardware of some physical computer.

The definition of a basic step does not specify the size of the constant that bounds the time required to execute the step, ignoring the exact value of these constants reflects the reality that the same