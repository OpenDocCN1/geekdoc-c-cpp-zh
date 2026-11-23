
must be the last call that will be executed in a function. If the tail call is to the function itself, the function is said to be tail recursive. Here's an example of a recursive tail call without a return value:

```
static void Recurse(int x) {
    Console.WriteLine("Value: " + x);
    if (x == 100000000)
        return;
    Recurse(x + 1);
}
```

Nothing happens after the tail call. This example iterates to 100000000, which is a bit too much to show in a sequence in this book — what's more, if you run it as a 32-bit application, you can observe a StackOverflowException ending the program run:

```
...
Value: 32189
Value: 32190
Value: 32191
Value: 32192
Value: 32193
Value: 32194
Value: 32195
Process is terminated due to StackOverflowException.
```

Here's what the sequence would be like if it only iterated to 4:

```
Main Program
Recurse(1)
    Is x == 4? => No
    Recurse(2)
        Is x == 4? => No
        Recurse(3)
            Is x == 4? => No
            Recurse(4)
                Is x == 4? => Yes
                Recurse(3) => nothing happens...
                Recurse(2) => nothing happens...
                Recurse(1) => nothing happens...
            Back in the main program
```

It is easy to see that in this case it would also be possible to follow the sequence without changing the outcome of any of the function calls:

```
Main Program
Recurse(1)
    Is x == 4? => No
    Recurse(2)
        Is x == 4? => No
        Recurse(3)
            Is x == 4? => No
            Recurse(4)
                Is x == 4? => Yes
            Back in the main program
```

The sequence skips the steps of going back through the call iterations. This is the idea of tail call optimizations. A compiler could recognize cases where tail calls are being performed (the recursive call is the last thing that happens in a function). In such cases, stack manipulation operations do not have to be performed, and an eventual return can be interpreted as a direct jump back to the original initiation point of the entire call sequence. Optimization takes away a lot of the overhead of function calls and eliminates the issue of stack overflows when call sequences are long.

The situation regarding tail call optimization on the .NET platform and in the C# language is a bit confusing. The CLR (Common Language Runtime) supports tail call optimization through a special tail instruction in IL. The C# compiler doesn’t generate that instruction, although the F# compiler does, for example. The execution infrastructure of the .NET environment offers a second point where this kind of optimization can be performed, which is the JIT compiler that translates IL into native assembly code. When JIT compiler optimizations are switched on, by default only in Release build mode in Visual Studio, the 64-bit JIT compiler can perform its own tail call optimizations, but unfortunately the 32-bit JIT compiler can’t. In some ways, having the JIT compiler make this step is a good thing because it covers all .NET languages equally. But the fact that the 32-bit and 64-bit versions behave differently makes it quite unfortunate that C#, unlike F#, doesn’t have language level support for tail call optimization.

## ACCUMULATOR PASSING STYLE

Accumulator passing style offers one approach to structuring a recursive algorithm so that it employs tail calls in situations where the easiest possible implementation would not do so. Consider this function:

```
static int CalcLengthSimple<T>(FCSColl::List<T> list) {
    return list.IsEmpty ? 0 :
        1 + CalcLengthSimple(list.Tail);
}
```

A special List<T> class, which will be described in more detail in Chapter 16, is used here. The important thing to know now is that it has two properties: Head, which contains the first element of the list, and Tail, which is an instance of List<T>. List<T> refers to the entire “rest of the list” — that is, all the elements with the exception of the one in Head.

The example recursive function calculates the length of the list using the fact that the length can be defined as one element plus the length of the remaining list, as returned by the Tail property. The base case of this recursion is the empty list, which has a length of 0. The implementation is not tail recursive, because the return value of each recursive call is used in the addition expression.

Now look at this alternative implementation:

```
static int CalcLengthAccumulator<T>(FCSColl::List<T> list, int accumulator) {
    return list.IsEmpty ?
        accumulator :
        CalcLengthAccumulator(list.Tail, accumulator + 1);
}
```

The function signature has changed to include the additional parameter accumulator. This parameter, in a way, takes on the job of the return value. In each iteration of the function, the accumulator contains the length of the list, as far as calculated to that point. As long as the list is not found to be empty, a recursive call is performed, the accumulator is incremented and the remainder of the list is passed. At some point down the chain, that remainder will be found to be empty, and the value in the accumulator is returned as the end result.

In this implementation, the recursive call to CalcLengthAccumulator is a tail call because there is nothing else that happens once that call returns. Of course the accumulator needs to be seeded on the initial call, like this:

```
int length = CalcLengthAccumulator(list, 0);
```

That a seed for the accumulator is needed by the function, and that the seed should be zero for a valid result, can be regarded as an implementation detail, which should not be visible to an outside caller. It is possible to create a wrapper implementation, which uses an inner function for the recursion. Here is how:

```
static int CalcLengthAccWrapper<T>(FCSColl::List<T> list) {
    Func<FCSColl::List<T>, int, int> accumulator = null;
    accumulator = (l, acc) => l.IsEmpty ? acc : accumulator(l.Tail, acc + 1);
    return accumulator(list, 0);
}
```

To make the lambda expression recursive, use the trick of assigning null to the accumulator variable first, and then redefining it while referring to itself under the variable name.

The accumulator lambda expression has the same implementation as the function CalcLengthAccumulator in the previous example, but it is now hidden inside a wrapper function with the same signature as the initial CalcLengthSimple function. accumulator is a tail-recursive function and can therefore benefit from any tail call optimization that may be performed by a compiler.

Finally, for comparison purposes, here is an implementation of the factorial calculation using accumulator passing style:

```
static int RecFactAcc(int x) {
    Func<int, int, int> acc = null;
    acc = (val, accVal) => val == 0 ? accVal : acc(val - 1, accVal * val);
    return acc(x, 1);
}
```

## CONTINUATION PASSING STYLE

Continuation passing style (CPS) is a technique that can be used for the same purpose as accumulator passing style: allowing the implementation of recursive algorithms using tail calls. CPS can often result in rather mind-bending logic, but it can be worth it because you can restructure complex algorithms to use tail calls. The examples in this section are not going to take things too far because the restrictions with tail call optimization mean that recursion in C# will never be the all-encompassing tool it is in full functional languages, but they should be enough to get you started in your own efforts. (There is a lot of information on CPS out there and there's much you can do with it beyond recursion, if you want to pursue this topic further.)

For a simple introduction, look at this function:

```
static int Times3(int x) {
    return x * 3;
}
```

The obvious task that the function performs is that of multiplying the input value by 3. The not-so-obvious task is in the return statement. Implementing a function this way is so natural that you almost don't notice yourself doing it, but the step of returning the value with a return statement has consequences to the overall structure of algorithm implementation. For instance, to calculate the result of 5 times 3 and output the result on the console, this is what you would do:

```
Console.WriteLine(Times3(5));
```

The point is that you're chaining your calls together by nesting them due to the way return values work syntactically in C#. This is intuitive in a mathematical sense, but from the sequential point of view common to imperative languages, it isn't intuitive at all — the innermost part of the overall expression is actually calculated first, then the outermost part.

The continuation in the term continuation passing style is meant to be the "rest of the calculation," or even the "rest of the process" in the context of a larger algorithm, at any given point in a process or calculation. So, at the point where you are calculating the result of 5 times 3, the continuation would be the operation that outputs that result on the console.

For example, here's an expression that has more than one step in itself: a * (b + c). Using function call syntax, you can write this as Mult(a, Add(b, c)) in C#. Outputting the result (as a placeholder for any operation that utilizes the result once it's calculated) is an additional step. The sequence of steps is as follows:

- 1. Add b and c.
- 2. Multiply the result by a.
- 3. Output the result.

At the point where step 1 is being performed, the continuation is the sequence of steps 2 and 3. At the point where step 2 is performed, the continuation is step 3.

Implementing the Times3 function in continuation passing style means passing the function an argument that represents the continuation. In reality, even functions that use CPS can usefully have return values, but for this example the return statement is going to be replaced by a call to the continuation. Here's the implementation:

```
static void Times3CPS(int x, Action<int> continuation) {
    continuation(x * 3);
}
