
![](img/3a2b81c338fc85031426a5c50f88eb20_236_0.png)

FIGURE 8.2 A bad interleaving for a stack with a peek operation that is incorrect in a concurrent program.

This interleaving has the effect of reordering the top two elements of the stack, so z ends up holding the wrong value.

myPeekHelperWrong and pop:

Similarly to the previous example, a pop operation (instead of a push) that views the intermediate state of myPeekHelperWrong can get the wrong (not last in, first out) answer:

```
Thread 1                  Thread 2 (calls myPeekHelperWrong)
=========================   ==================================
stk.push(x);
stk.push(y);
E z = stk.pop();          E ans = stk.pop();
                          stk.push(ans);
                          return ans;
```

myPeekHelperWrong and myPeekHelperWrong:

Finally, two threads both calling myPeekHelperWrong causes race conditions. First, if stk initially has one element, then a bad interleaving of the two calls could raise a StackEmptyException, which should happen only when a stack has zero elements:

```
Thread 1
E ans = stk.pop();
stk.push(ans);
return ans;
Thread 2 (calls myPeekHelperWrong)
E ans = stk.pop(); // exception!
```

Second, even if the stack has more than one element, we can extend the interleaving above to swap the order of the top two elements, which will cause later pop operations to get the wrong answer.

```
Thread 1
E ans = stk.pop();
stk.push(ans);
return ans;
Thread 2 (calls myPeekHelperWrong)
E ans = stk.pop();
stk.push(ans);
return ans;
```

In general, bad interleavings can involve any number of threads using any operations. The defense is to define large enough critical sections such that every possible thread schedule is correct. Because push, pop, and isEmpty are synchronized, we do not have to worry about calls to these methods being interleaved with each other. To implement peek correctly, the key insight is to realize that its intermediate state must not be visible, and therefore we need its calls to pop and push to be part of one critical section instead of two separate critical sections. As Section 8.5 discusses in more detail, making your critical sections large enough—but not too large—is an essential task in concurrent programming.

## 8.4.2 DATA RACES: WRONG EVEN WHEN THEY LOOK RIGHT

This section provides more detail on the rule that data races—simultaneous read/write or write/write of the same field—must be avoided even if it “seems like” the program would be correct anyway.

For example, consider the Stack implementation from Section 8.4.1, and suppose we omit synchronization from the isEmpty method. Given everything we have discussed so far, doing so seems okay, if perhaps a bit risky. After all, isEmpty reads only the index field, and since all the other critical sections write to index at most once, it cannot be that isEmpty observes an intermediate state of another critical section: it would see index either before or after it was updated—and both possibilities remain when isEmpty is properly synchronized.

Nonetheless, omitting synchronization introduces data races with concurrent push and pop operations. As soon as a Java program has a data race, it is extremely difficult to reason about what might happen. (The author of this chapter is genuinely unsure if the stack implementation is correct with isEmpty unsynchronized.) In the C++11 standard, it is impossible to do such reasoning: any program with a data race is as wrong as a program with an array-bounds violation. So data races must be avoided. The rest of this section gives some indication as to why and a little more detail on how to avoid data races.

## Inability to reason in the presence of data races

Let us consider an example that is simpler than the stack implementation but is so simple that we will not motivate why anyone would write code like this:

```
class C {
private:
    int x = 0;
    int y = 0;

    void f() {
        x = 1; // Line A
        y = 1; // Line B
    }

    void g() {
        int a = y; // line C
        int b = x; // line D
        assert(b >= a);
    }
}
```

Suppose we have two threads operating on the same instance of C, one calling f and the other calling g. Notice f and g are not synchronized, leading to potential data races on fields x and y. Therefore, the assertion in g can fail. But there is no interleaving of operations that justifies the assertion failure! Here we prove that all interleavings are correct. Then Section 8.4.2 explains why the assertion can fail anyway.

- If a call to g begins after at least one call to f has ended, then x and y are both 1, so the assertion holds.
- Similarly, if a call to g finishes before any call to f begins, then x and y are both 0, so the assertion holds.
- So we need only concern ourselves with a call to g that is interleaved with the first call to f. One way to proceed is to consider all possible interleavings of the lines marked A, B, C, and D and show the assertion holds under all of them. Because A must precede B and C must precede D, there are only six such interleavings: ABCD, ACBD, CABD, CADB, and CDAB. Manual inspection of all six possibilities completes the proof.

A more illuminating approach is a proof by contradiction: Assume the assertion fails, meaning (b < a). Then a==1 and b==0. Since a==1, line B happened before line C. Since (1) A must happen before B, (2) C must happen before D, and (3) "happens before" is a transitive relation, so A must happen before D. But then b==1, and the assertion holds.

## Partial explanation of why data races are disallowed

To understand fully why one cannot always reason in terms of interleavings requires taking courses in compilers and/or computer architecture.

Compilers typically perform optimizations to execute code faster without changing its meaning. If we required compilers to never execute the possible interleavings, then it would be too difficult for compilers to be effective. Therefore, language definitions allow compilers to do things such as execute line B above before line A. Now, in this simple example, there is no reason why the compiler would do this reordering. The point is that it is allowed to, and in more complicated examples with code containing loops and other features there are reasons to do so. Once such a reordering is allowed, the assertion is allowed to fail. Whether it will ever do so depends on exactly how a particular Java implementation works.

Similarly, in hardware, there is not really one single shared memory containing a single copy of all data in the program. Instead there are various caches and buffers that let the processor access some memory faster than other memory. As a result, the hardware has to keep track of different copies of things and move things around. As it does so, memory operations might not become “visible” to other threads in the order they happened in the program. As with compilers, requiring the hardware to expose all reads and writes in the exact order they happen is considered too onerous from a performance perspective.

To be clear, compilers and hardware cannot just “do whatever they want.” All this reordering is completely hidden from you, and you never need to worry about it if you avoid data races. This issue is irrelevant in single-threaded programming because with one thread you can never have a data race.

## The grand compromise

One way to summarize the previous section is in terms of a “grand compromise” between programmers who want to be able to reason easily about what a program might do and compiler/hardware implementers who want to implement things efficiently and easily.

- The programmer promises not to write data races.
- The implementers promise that if the programmer does his/her job, then the implementation will be indistinguishable from one that does no reordering of memory operations. That is, it will preserve the illusion that all memory operations are interleaved in a global order.

Why is this compromise the state of the art rather than a more extreme position of requiring the implementation to preserve the “interleaving illusion” even in the presence of data races? In short, it would make it much more difficult to develop compilers and processors. And for what reason? Just to support programs with data
