reference const_adapt::top ()
const_reference const_adapt::top () const
reference const_adapt::front ()
const_reference const_adapt::front () const

+   - All forms, if provided, return the next element.
+   - For a stack, both forms of top are provided, which return the element that was inserted last.
+   - For a queue, both forms of front() are provided, which return the element that was inserted first.
+   - For a priority queue, only the second form of top() is provided, which yields the element with the maximum value. If more than one element has the maximum value, it is undefined which element it returns.
+   - The caller has to ensure that the container adapter contains an element (size()>0); otherwise, the behavior is undefined.
+   - The forms that return a nonconstant reference allow you to modify the next element while it is in the stack/queue. It is up to you to decide whether this is good style.
+   - Before C++11, the return type was (const) value_type&, which usually should be the same.

void const_adapt::pop ()

+   - Removes the next element from the container adapter.
+   - For a stack, the next element is the one that was inserted last.
+   - For a queue, the next element is the one that was inserted first.
+   - For a priority queue, the next element is the one with the maximum value. If more than one element has the maximum value, it is undefined which element it removes.
+   - This function has no return value. To proceed this next element, you must call top() (or front()) first.
+   - The caller must ensure that the container adapter contains an element (size()>0); otherwise, the behavior is undefined.

reference queue::back ()
const_reference queue::back () const

+   - Both forms return the last element of a queue. The last element is the one that was inserted after all other elements in the queue.
+   - The caller must ensure that the queue contains an element (size()>0); otherwise, the behavior is undefined.
+   - The first form for nonconstant queues returns a reference. Thus, you could modify the last element while it is in the queue. It is up to you to decide whether this is good style.
+   - Before C++11, the return type was (const) value_type&, which usually should be the same.
+   - Provided for queue<> only.