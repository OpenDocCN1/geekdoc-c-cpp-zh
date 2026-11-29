# Avoiding Data Races

+   Mutexes; Multiple Locks; call_once(); Condition Variables

+   •

# Task-Based Concurrency

+   **future** and **promise**; **promise**; **packaged_task**; **future**; **shared_future**; **async()**; A Parallel **find()** Example

+   •

# Advice

ptg10564057

# 42.1 Introduction

Concurrency – the execution of several tasks simultaneously – is widely used to improve throughput (by using several processors for a single computation) or to improve responsiveness (by allowing one part of a program to progress while another is waiting for a response).

The C++ standard support for concurrency is introduced in a tutorial manner in §5.3. This chapter and the previous one provide a more detailed and systematic view.

We call an activity potentially executed concurrently with other activities a *task*. A *thread* is the system-level representation of a computer’s facilities for executing a task. A **thread** can execute a task. A **thread** may share an address space with other **threads**. That is, all **threads** in a single address space can access the same memory locations. One of the central challenges of the programmer of a concurrent system is to make sure that **threads** access memory in a sensible manner.

1210

# Threads and Tasks