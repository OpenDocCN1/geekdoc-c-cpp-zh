# 42.2.1 Identity

Each thread of execution has a unique identifier represented as a value of type **thread::id**. If a **thread** does not represent a thread of execution, its id is the default id{}. The id of a **thread** t can be obtained by a call of t.get_id().

The id of the current **thread** can be obtained by this_thread::get_id() (§42.2.6).

A **thread** can have its id be id{} if

+   - it has not had a task assigned,
+   - it has terminated,
+   - it has been moved from, or
+   - it has been detach()ed.

Every **thread** has an id, but a system thread may still be running even though it does not have an id (i.e., after a detach()).

A **thread::id** can be copied, and ids can be compared with the usual comparison operators (===, <, etc.), output using << , and hashed with a specialization hash<thread::id> (§31.4.3.4). For example: **void print_id(thread& t)**

```
{

```