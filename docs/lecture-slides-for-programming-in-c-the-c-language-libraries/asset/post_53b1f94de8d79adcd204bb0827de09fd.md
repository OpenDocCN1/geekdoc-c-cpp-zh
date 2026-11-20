
- A **torn read** is a read operation that (due to lack of atomicity) has only partially read its value when another (concurrent) write operation on the same location is performed.

- Consider a two-byte unsigned (big-endian) integer variable `x`, which is initially 1234 (hexadecimal).

- Suppose that the following (nonatomic) memory operations overlap in time:

  - thread 1 reads `x`; and

  - thread 2 writes 5678 (hexadecimal) to `x`.

- Initially, `x` is 1234:

| Byte 0 | Byte 1 |
|---|---|
| 12 | 34 |

- Thread 1 reads 12 from the first byte of `x`.

- Thread 2 writes 56 and 78 to the first and second bytes of `x`, respectively, yielding:

| Byte 0 | Byte 1 |
|---|---|
| 56 | 78 |

- Thread 1 reads the second byte of `x` to obtain the value 78.

- The value read by thread 1 (i.e., 1278) is neither the value of `x` prior to the write by thread 2 (i.e., 1234) nor the value of `x` after the write by thread 2 (i.e., 5678).

A torn write is a write operation that (due to lack of atomicity) has only partially written its value when another (concurrent) read or write operation on the same location is performed.

Consider a two-byte unsigned (big-endian) integer variable x, which is initially 0.

Suppose that the following (nonatomic) memory operations overlap in time:

- thread 1 writes 1234 (hexadecimal) to x; and
- thread 2 writes 5678 (hexadecimal) to x.

Initially, x is 0:

| Byte 0 | Byte 1 |
|---|---|
| 00 | 00 |

Thread 1 writes 12 to the first byte of x, yielding:

| Byte 0 | Byte 1 |
|---|---|
| 12 | 00 |

Thread 2 writes 56 and 78 to the first and second bytes of x, respectively, yielding:

| Byte 0 | Byte 1 |
|---|---|
| 56 | 78 |

Thread 1 writes 34 to the second byte of x, yielding:

| Byte 0 | Byte 1 |
|---|---|
| 56 | 34 |

The resulting value in x (i.e., 5634) is neither the value written by thread 1 (i.e., 1234) nor the value written by thread 2 (i.e., 5678).

## SC Data-Race Free (SC-DRF) Memory Model

- From a programmability standpoint, SC is extremely desirable, as it allows one to reason easily about the behavior of a multithreaded program.

- Unfortunately, as we saw earlier, SC precludes almost all useful compiler optimizations and hardware optimizations.

- As it turns out, if we drop the requirement that all memory operations be atomic and then restrict programs to be data-race free, SC can be provided while still allowing most compiler and hardware optimizations.

- This observation is the motivation behind the so called SC-DRF memory model.

- The sequential-consistency for data-race free programs (SC-DRF) model provides SC only for programs that are data-race free.

- The data-race free constraint is not overly burdensome, since data races will likely result in bugs anyhow.

- Several programming languages have used SC-DRF as the basis for their memory model, including C++, C, and Java.

- The C++ programming language employs, at its default memory model, the SC-DRF model.

- Again, with the SC-DRF model, a program behaves as if its execution is sequentially consistent, provided that the program is data-race free.

- Support is also provided for other (more relaxed) memory models.

- For certain memory accesses, it is possible to override the default (i.e., SC-DRF) memory model, if desired.

- The execution of a program that is not data-race free results in undefined behavior.

## Section 3.5.4

## Thread Management

- std::thread class provides means to create new thread of execution, wait for thread to complete, and perform other operations to manage and query state of thread

- thread object may or may not be associated with thread (of execution)

- thread object that is associated with thread said to be joinable

- default constructor creates thread object that is unjoinable

- can also construct thread object by providing callable entity (e.g., function or functor) and arguments (if any), resulting in new thread invoking callable entity

- thread function provided with copies of arguments so must use reference wrapper class like std::reference_wrapper for reference semantics

- thread class is movable but not copyable

- each thread object has ID

- IDs of joinable thread objects are unique

- all unjoinable thread objects have same ID, distinct from ID of every joinable thread object

## The std::thread Class (Continued)

- join operation waits for thread object's thread to complete execution and results in object becoming unjoinable

- detach operation dissociates thread from thread object (allowing thread to continue to execute independently) and results in object becoming unjoinable

- using thread object as source for move operation results in object becoming unjoinable

- if thread object joinable when destructor called, exception is thrown

- hardware_concurrency member function returns number of hardware threads that can run simultaneously (or zero if not well defined)

- thread creation and join operations establishes synchronizes-with relationship (to be discussed later)

## Member Types

| Member Name | Description |
|---|---|
| id | thread ID type |
| native_handle_type | system-dependent handle type for underlying thread entity |

## Construction, Destruction, and Assignment

| Member Name | Description |
|---|---|
| constructor | construct thread (overloaded) |
| destructor | destroy thread |
| operator= | move assign thread |

## Member Functions

| Member Name | Description |
| :--- | :--- |
| joinable | check if thread joinable |
| get_id | get ID of thread |
| native_handle | get native handle for thread |
| hardware_concurrency (static) | get number of concurrent threads supported by hardware |
| join | wait for thread to finish executing |
| detach | permit thread to execute independently |
| swap | swap threads |

## Example: Hello World With Threads

```
1 #include <iostream>
2 #include <thread>
3
4 void hello()
5 {
6     std::cout << "Hello World!\n";
7 }
8
9 int main()
10 {
11     std::thread t(hello);
12     t.join();
13 }
```

```
1 #include <iostream>
2 #include <thread>
3
4 int main()
5 {
6     std::thread t([]() {
7         std::cout << "Hello World!\n";
8     });
9     t.join();
10 }
```

```
#include <iostream>
#include <thread>

void doWork(int i, int j)
{
    std::cout << i << ' ' << j << '\n';
}

int main()
{
    int i = 42;
    std::thread t1(doWork, i, 1);
    t1.join();
}
```

```cpp
#include <iostream>
#include <vector>
#include <functional>
#include <thread>

void doWork(const std::vector<int>& v)
{
    for (auto i : v) {
        std::cout << i << '\n';
    }
}

int main()
{
    std::vector v{1, 2, 3, 4};

    // copy semantics
    std::thread t1(doWork, v);
    t1.join();

    // reference semantics
    std::thread t2(doWork, std::ref(v));
    t2.join();
}
```

## Example: Thread-Function Argument Passing (Move Semantics)

```
1 #include <iostream>
2 #include <vector>
3 #include <utility>
4 #include <thread>
5
6 void doWork(std::vector<int>&& v)
7 {
8     for (auto i : v) {
9         std::cout << i << '\n';
10     }
11 }
12
13 int main()
14 {
15     std::vector v{1, 2, 3, 4};
16

17     // move semantics
18     std::thread t1(doWork, std::move(v));
19     t1.join();
20 }
```

## Example: Moving Threads

```
1 #include <thread>
2 #include <iostream>
3 #include <utility>
4
5 // Return a thread that prints a greeting message.
6 std::thread makeThread() {
7     return std::thread([](){
8         std::cout << "Hello World!\n";
9     });
10 }
11
12 // Return the same thread that was passed as an argument.
13 std::thread identity(std::thread t) {
14     return t;
15 }
16
17 int main() {
18     std::thread t1(makeThread());
19     std::thread t2(std::move(t1));
20     t1 = std::move(t2);
21     t1 = identity(std::move(t1));
22     t1.join();
23 }
```
