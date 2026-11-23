# Enqueue / Insert

+   1. Add the new element at the end of the array. This keeps the structure as a complete binary tree, but it might no longer be a heap since the new element might have a value greater than its parent value.
+   2. Swap the new element with its parent until it has value greater than its parent value.
+   3. Step 2 will terminate when the new element reaches the root or when the new element's parent have a value greater than or equal to the new element's value.

Let us take an example of the Max heap created in the above example.

![](bbox=[0.273, 0.4, 0.703, 0.642])

Let us take an example by inserting element with value 9 to the heap. The element is added to the end of the heap array. Now the value will be proclate up by comparing it with the parent. The value is added to index 8 and its parent will be (N-1)/2 = index 3.