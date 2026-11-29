Consider the classical example of two **threads** communicating by passing messages through a **queue**. For simplicity, I declare the **queue** and the mechanism for avoiding race conditions on that **queue** global to the producer and consumer:

```
class Message {
// object to be communicated
// ...
};
queue<Message> mqueue; // the queue of messages
condition_variable mcond;
// the var iable communicating events
mutex mmutex; // the locking mechanism
```

The types queue, condition_variable, and mutex are provided by the standard library.

The consumer() reads and processes Messages:

```
void consumer()
ptg10564057
{
while(true) {
unique_lock<mutex> lck{mmutex};
// acquire mmutex
while (mcond.wait(lck)) /* do nothing */; // release lck and wait;
```