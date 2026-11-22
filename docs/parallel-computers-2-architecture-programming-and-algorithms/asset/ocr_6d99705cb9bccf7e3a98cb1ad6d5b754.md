first fundamental described in the introduction. However, what of the rules concerning communication between these processes? Sequentially constructed processes may share memory, for they will be executed on a single processor and reflect the flow of control found in other sequential languages. However, the constituent processes of a PAR constructor are not allowed to share memory, even though they may be executing on the same processor. All communication between parallel processes in OCCAM must be via communication links joining those processes. These are called OCCAM channels. They are labelled and provide point-to-point, unbuffered communication between the processes to which they are attached.

All active OCCAM processes are constructed from three primitive processes, namely input, output and assignment. Input and output are the communication primitives and are used in pairs between parallel processes, using a named channel. For example:

```
PAR
  chan!a <- b
chan?c
```

The two parallel primitive processes communicate with each other by writing (!) and reading (?) across the named channel 'chan'. This constructed process is formally equivalent to the assignment process below, assignment being the other primitive process in OCCAM:

```
c:= a + b
```

The only way to write this action in a parallel way would be to assign from one processor to another. A little more thought will reveal that this transformation from assignment to communication is one which introduces parallelism from a sequential construct.

There are two further primitive processes, but these do no useful work. The SKIP process starts, does nothing and terminates, and is used where the OCCAM syntax requires a process in a constructor, but the algorithm requires no action. The second process that does nothing is the STOP process. As its name implies, this process starts, does nothing, but does not terminate.

For example, the process

```
SEQ
  A
  B
STOP
C
```