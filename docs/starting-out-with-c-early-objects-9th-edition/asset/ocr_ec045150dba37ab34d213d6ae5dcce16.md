toward the rear of the queue. This logically removes the front item from the queue and eliminates the need to copy the remaining items to their neighboring elements.

With this approach, as items are added and removed, the queue gradually “crawls” toward the end of the array. This is illustrated in Figure 18-11. The shaded squares represent the queue elements (between the front and rear).

![](bbox=[0.12, 0.2, 0.88, 0.38])

The problem with this approach is that the rear index cannot move beyond the last element in the array. The solution is to think of the array as circular instead of linear. When an item moves past the end of a circular array, it simply wraps around to the beginning. For example, consider the queue depicted in Figure 18-12.

![](bbox=[0.12, 0.48, 0.88, 0.59])

The value 3 is at the rear of the queue, and the value 7 is at the front of the queue. Now, suppose an enqueue operation is performed, inserting the value 4 into the queue. Figure 18-13 shows how the rear of the queue wraps around to the beginning of the array.

![](bbox=[0.12, 0.68, 0.88, 0.79])

So, what is the code for wrapping the rear marker around to the opposite end of the array? One straightforward approach is to use an if statement such as

```
if (rear == queueSize - 1)
    rear = 0;
else
    rear++;
```