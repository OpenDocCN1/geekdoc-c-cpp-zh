value of each element. We identify the beginning and the end of a sequence by a pair of iterators. An *iterator* is an object that identifies an element of a sequence. We can think of a sequence like this:

![](bbox=[0.285, 0.153, 0.785, 0.242])

Here, begin and end are iterators; they identify the beginning and the end of the sequence. An STL sequence is what is usually called “half-open”; that is, the element identified by begin is part of the sequence, but the end iterator points one beyond the end of the sequence. The usual mathematical notation for such sequences (ranges) is [begin:end). The arrows from one element to the next indicate that if we have an iterator to one element we can get an iterator to the next.

What is an iterator? An iterator is a rather abstract notation:

+   - An iterator points to (refers to) an element of a sequence (or one beyond the last element).
+   - You can compare two iterators using == and !=.
+   - You can refer to the value of the element pointed to by an iterator using the unary * operator (“dereference” or “contents of”).
+   - You can get an iterator to the next element by using ++.

For example, if p and q are iterators to elements of the same sequence:

| Operation | Description |
| :--- | :--- |
| p==q | true if and only if p and q point to the same element or both point to one beyond the last element |
| p!=q | !(p==q) |
| *p | refers to the element pointed to by p |
| *p=val | writes to the element pointed to by p |
| val=*p | reads from the element pointed to by p |
| ++p | makes p refer to the next element in the sequence or to one beyond the last element |

Clearly, the idea of an iterator is related to the idea of a pointer (§17.4). In fact, a pointer to an element of an array is an iterator. However, many iterators are not just pointers; for example, we could define a range-checked iterator that throws an exception if you try to make it point outside its [begin:end) sequence or