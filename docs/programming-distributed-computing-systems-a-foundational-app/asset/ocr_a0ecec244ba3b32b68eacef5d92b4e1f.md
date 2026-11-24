point for more complex program specifications. In this section, we specify these three examples and we describe their significance in concurrent computation.

# 1.4.1 Reference Cell

A reference cell models stateful computation, i.e., a cell contains mutable state. A simple cell can be created, updated, and queried by other concurrent computations. A reference cell is perhaps the simplest stateful concurrent program that illustrates issues such as nondeterminism: For example, if both an update and a query are concurrently issued, the order of request processing will determine the result received by the querying process. Even though a reference cell is a very simple example, it is at the basis of all stateful computation, including databases and more complex information systems.

# 1.4.2 Mutual Exclusion

Mutual exclusion refers to the need of two or more concurrent computations to coordinate and avoid executing at the same time some critical region of code. For example, if two computations are using a shared resource—for instance, a printer—it is important that they take turns, or else the result will not be as desired. You might thus end up with words from two different documents printed on the same page. Mutual exclusion is perhaps the simplest illustration of the need for coordination of concurrent activities. A useful abstraction for guaranteeing mutual exclusion is the notion of semaphores. It forms the basis for more complex coordination mechanisms such as distributed transactions.

# 1.4.3 Dining Philosophers

A typical example of the complexities of concurrent computation is the famous dining philosophers scenario. Consider n philosophers, Ph1, ..., Phn-1, dining at a round table containing n chopsticks ch1, ..., chn-1 where each chopstick is shared by two consecutive philosophers (see figure 1.1 for an example with n = 4). Each philosopher uses the following sequential algorithm:

+   1. Pick up the left chopstick, if available.
+   2. Pick up the right chopstick, if available.
+   3. Eat.
+   4. Release both chopsticks.
+   5. Think.
+   6. Go to 1.