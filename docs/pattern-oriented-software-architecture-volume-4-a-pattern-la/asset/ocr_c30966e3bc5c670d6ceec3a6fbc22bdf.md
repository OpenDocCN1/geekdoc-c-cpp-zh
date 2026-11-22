# Execute-Around Object **

When implementing an adaptable and extensible Encapsulated Implementation (313), a Scoped Locking (390) arrangement, or a Wrapper Facade (459) that encapsulates a resource ... ... we need to execute a pair of actions around a sequence of C++ statements.

****

In C++, paired actions—in which a function is called before some statement sequence and a corresponding function afterwards—are commonly associated with resource acquisition and release. Pre- and post-sequence actions are a common feature of block-scoped resource management, for example to allocate memory, use it, and deallocate it. Programming such action pairs explicitly for each such sequence in an application, however, is error-prone, not exception-safe, and leads to repetitive code.

Practice shows that it is easy to forget the action following the sequence. First, developers must make sure that the action is executed in every return path out of the sequence, whether unlocking a lock, releasing a resource, deleting an object. Second, when exceptions are thrown, they can bypass the post-sequence action, further complicating matters.

Therefore:

Provide a helper class whose constructor implements the pre-sequence action and whose destructor the post-sequence action. Define an object of this class on the stack before the sequence of statements, and provide its constructor with the necessary arguments to perform the pre- and post-sequence actions.

![](bbox=[0.14, 0.72, 0.9, 0.85])