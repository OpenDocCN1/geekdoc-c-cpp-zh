operators exactly as it is supposed to. Nonetheless, it is incorrect because a peek operation is not supposed to modify the stack. While the overall result is the same stack if the code runs without interleaving from other threads, the code produces an intermediate state that other threads should not see or modify. This intermediate state would not be observable in a single-threaded program or in our correct version that made the entire method body a critical section.

To show why the wrong version can lead to incorrect behavior, we can demonstrate interleavings with other operations such that the stack does the wrong thing. Writing out such interleavings is good practice for reasoning about concurrent code and helps determine what needs to be in a critical section. In our small example, myPeekHelperWrong causes race conditions with all other stack operations, including itself.

```
myPeekHelperWrong and isEmpty():
```

If a stack is not empty, then isEmpty should return false. Suppose two threads share a stack stk that has one element in it. If one thread calls isEmpty and the other calls myPeekHelperWrong, the first thread can get the wrong result:

```
Thread 1                                      Thread 2 (calls myPeekHelperWrong)
---------------------------------------------------------------------------
boolean b = isEmpty();                        E ans = stk.pop();
                                              stk.push(ans);
                                              return ans;
```

Figure 8.2 shows how this interleaving produces the wrong result when the stack has one element. Notice there is nothing wrong with what “Java is doing” here. It is the programmer who wrote myPeekHelperWrong such that it does not behave like a peek operation should. Yet the code that gets the wrong answer is isEmpty, which is another reason debugging concurrent programs is difficult.

```
myPeekHelperWrong and push:
```

Another key property of stacks is that they return elements in last in, first out order. But consider this interleaving, where one of Thread 1’s push operations happens in the middle of a concurrent call to myPeekHelperWrong.

```
Thread 1                                      Thread 2 (calls myPeekHelperWrong)
---------------------------------------------------------------------------
stk.push(x);                                  E ans = stk.pop();
stk.push(y);                                  stk.push(ans);
                                              return ans;
E z = stk.pop();
```