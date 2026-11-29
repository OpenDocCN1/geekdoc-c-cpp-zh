**notify_one()** to wake a possibly blocked consumer, and implicitly releases the **mutex**. I provided an rvalue version of **put()** so that we can transmit objects of types that have move, but not copy, operations, such as **unique_ptr** (§5.2.1, §34.3.1) and **packaged_task** (§42.4.3).

I used **notify_one()** rather than **notify_all()** because I only added one element and wanted to keep **put()** simple. The possibility of multiple consumers and the possibility of consumers falling behind the producer might make me reconsider.

The **get()** is a bit more complicated because it should only block its **thread** if the **mutex** precludes access or if the queue is empty:

```
template<typename T>
void Sync_queue::get(T& val)
{
    unique_lock<mutex> lck(mtx);
    cond.wait(lck,[this]{ return !q.empty(); });
    val=q.front();
    q.pop_front();
}
```

A caller of **get()** will remain blocked until the **Sync_queue** is nonempty.

I used a **unique_lock** rather than a plain **lock_guard** because the **lock_guard** is optimized for simplicity and does not offer the operations needed to unlock and relock the **mutex**.

I used **this** to enable the lambda to access the **Sync_queue** object (§11.4.3.3).

I return the value from **get()** through a reference argument, rather than as a return value, to be sure that an element type with a copy constructor that can throw will not cause trouble. That is the conventional technique (e.g., the STL **stack** adaptor provides **pop()** and the containers provide **front()**). Writing a general **get()** that directly returns a value is possible, but surprisingly tricky. For an example, see **future<T>::get()** (§42.4.4).

A simple producer-consumer pair can be very simple:

```
Sync_queue<Message> mq;

void producer()
{
    while (true) {
        Message m;
        // ... fill m ...
        mq.put(m);
    }
}

void consumer()
{
    while (true) {
        Message m;
        mq.get(m);
        // ... use m ...
    }
}
```