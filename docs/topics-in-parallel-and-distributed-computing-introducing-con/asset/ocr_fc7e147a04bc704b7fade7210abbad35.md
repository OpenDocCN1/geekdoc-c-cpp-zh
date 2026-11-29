a reason to wake up—in this case, when there is something to `get` from the queue. Since the parent sleeps for 5 s, the child ends up blocking for approximately 5 s as well. Finally the parent process sends the string “Jimmy”, the child process unblocks and stores “Jimmy” in the variable `name`, and prints. Note also the addition of some print statements to give the programmer a visual indication of what is happening while the code is running. This is an important programming and debugging skill for introductory programmers to practice.

# Sample key ideas

+   - A queue is like standing in line. The first thing in is the first thing out.
+   - put and get can be used for any processes to communicate by sending and receiving data.
+   - If a process tries to get data from an empty queue, it will sleep until some other process puts data in the queue.

# 3.7.2 EXTENDED COMMUNICATION VIA A QUEUE

After the simple example above, it is helpful to provide an immediate opportunity for student practice, even for a very small expansion of the problem. This enables students to do something active, thereby facilitating the transfer of these concepts into long-term memory. The following exercise is provided:

Copy the code in Figure 3.10 as a basis for greet2 and sendName2. Modify the code so that greet2 expects to receive five names, which are sent by sendName2. Each function should accomplish this by sending/receiving one name at a time, in a loop.

While this exercise seems rather simple to experienced programmers, the newness of queues is sufficient to make many students pause. Thus, this exercise provides an excellent opportunity to remind students of the utility of pseudocode. This crucial problem-solving technique frees students from most concerns of syntax, and so the overall program structure is then not too difficult to determine. And so, part way through this exercise, it is useful to work with the students in developing the pseudocode in Figure 3.11. Once this pseudocode has been developed, the actual code comes much more easily. Figure 3.12 shows a solution.

# Sample key ideas

+   - Sometimes you can get by without using locks if processes are waiting for other reasons.
+   - import moduleName means I have to say moduleName. functionName.from moduleName import functionName means I can just say functionName.