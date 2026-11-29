no thread can observe an invariant-violating intermediate state produced by another thread. What invariants matter for program correctness depends on the program.

Let us consider an extended example using a basic implementation of a bounded-size stack. (This is not an interesting data structure; the point is to pick a small example so we can focus on the interleavings. Section 8.7.2 discusses an alternative to throwing exceptions for this kind of stucture.)

```
class Stack<E> {
private E[] array;
private int index = 0;
Stack(int size) {
array = (E[]) new Object[size];
}
synchronized boolean isEmpty() {
return index==0;
}
synchronized void push(E val) {
if(index==array.length)
throw new StackFullException();
array[index++] = val;
}
synchronized E pop() {
if(index==0)
throw new StackEmptyException();
return array[--index];
}
}
```

The key invariant is that if index>0 then index-1 is the position of the most recently pushed item that has not yet been popped. Both push and pop temporarily violate this invariant because they need to modify index and the contents of the array. Even though this is done in one Java statement, it does not happen all at once. By making each method synchronized, we ensure no thread using these operations can see an incorrect intermediate state. This effectively ensures there is some global order of calls to isEmpty, push, and pop. That order might differ across different executions because scheduling is nondeterministic, but the calls will not be interleaved.

Also notice there are no data races because array and size are accessed only while holding the lock. Not holding the lock in the constructor is fine because a new object is not yet reachable from any other thread. The new object that the constructor produces (i.e., the new instance of Stack) will have to be assigned to some thread-shared location before a second thread can use it, and such an assignment will not happen until after the constructor finishes executing.1