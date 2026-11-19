is a small decrease in the BVA value; we chose to ignore it because the qualifier is rarely used and is often used incorrectly. We would use a weight of three (0, 1, MAXINT) for function arguments with the type classification NATURAL in the Ada programming language, since the proper use of this type is more likely to be enforced by an Ada compiler.

The storage class qualifiers static, register, and extern were also ignored in our BVA computations, since they specify where and how the data type is stored, not what the set of possible values is.

As an example of the calculation of this metric, consider the C code implementation of the following stack:

```
struct stack
{
    int ITEM[MAXSTACK];
    int top;
};
```

There are two fields in this structured data type: an array of fixed size whose name is ITEM and whose entries are integers, and an integer variable named top. Any function that uses a parameter of this stack data type has to consider the two fields. The second field, top, has an infinite range (if we ignore the construction of a stack) and has several likely candidates to select for black-box testing. The five cases that we use are: -1, 0, 1, MAXSTACK, MAXSTACK + 1, assuming that top takes only values either inside or near the range of index values.

The array indices are tested at the upper and lower bounds plus or minus 1; the test cases are 0, 1, 2, MAXSTACK - 1, MAXSTACK, MAXSTACK + 1. Thus the total number of test cases to be added to the value of the BVA metric is 5 x 6, or 30.

The count of the number of cases for the BVA metric will be different in programming languages that support strong typing and run-time checking. For example, a definition of a stack in Ada might look like

```
record STACK is
ITEM: array(1 .. MAXSTACK) of integer;
TOP: integer range 0 .. MAXSTACK;
end STACK;
```

There are still two fields in this structured data type that must be considered by any function that uses a parameter of this stack data type. The second field, TOP, has a finite range and has several obvious values to select for black-box testing. The four cases that we use are 0, 1, MAXSTACK - 1, and MAXSTACK. This implementation of a stack in Ada has a BVA metric value of 4 x 4, or 16.

Note that neither count makes use of the typical way in which a stack is used (access to the stack is usually limited to the top element of the stack, which should be done only