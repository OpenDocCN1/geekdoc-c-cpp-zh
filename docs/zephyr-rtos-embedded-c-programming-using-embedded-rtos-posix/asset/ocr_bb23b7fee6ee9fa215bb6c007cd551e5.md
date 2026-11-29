Heuristics to use to increase the delivery rate include the following:

+   - Making the listeners fast and, where necessary, offloading more time-consuming processing by submitting that work to a workqueue
+   - Assigning producer threads a high priority to avoid losses
+   - Ensuring there are sufficient CPU resources available for observers to consume the data produced in a timely manner
+   - Considering the use of message queues or pipes for fast transfer of streams of bytes

# ZBus Message Delivery Sequence Guarantees

Listeners, being synchronous observers, will follow the channel definition sequence as their notification and message consumption sequence. Subscribers, on the other hand, which behave asynchronously, although they will receive notifications in the channel definition sequence, will consume the data when they run next. As a result, the priority assigned to the subscribers will serve to define the reaction sequence.

In ZBus applications, all listeners (whether static or dynamic) will receive a given message before any of the subscribers receive the notification for that message. The rule for the sequence of delivery is that the order, from first to last, will be (SRLSRS)

+   - Static listeners, then
+   - Runtime listeners, then
+   - Static subscribers, and finally
+   - Runtime subscribers