It would make little sense in calling `exec()` before `fork()`. This is because, a child would not get created and `exec()` would simply overwrite the main process itself. As a result, no statement beyond the call to `exec()` would ever get executed. Hence `fork()` and `exec()` usually go hand in hand.

# Zombies and Orphans

We know that the `ps -a` command lists all the running processes. But from where does the `ps` program get this information? Well, Linux maintains a table containing information about all the processes. This table is called 'Process Table'. Apart from other information, the process table contains an entry of 'exit code' of the process. This integer value indicates the reason why the process was terminated. Even though the process comes to an end, its entry would remain in the process table until such time that the parent of the terminated process queries the exit code. This act of querying deletes the entry of the terminated process from the process table and returns the exit code to the parent that raised the query.

When we fork a new child process and the parent and the child continue to execute there are two possibilities—either the child process ends first or the parent process ends first. Let us discuss both these possibilities.

+   (a) Child terminates earlier than the parent

In this case, till the time parent does not query the exit code of the terminated child the entry of the child process would continue to exist. Such a process in Linux terminology is known as a 'Zombie' process. Zombie means ghost, or in plain simple Hindi a 'Bhoot'. Moral is, a parent process should query the process table immediately after the child process has terminated. This would prevent a Zombie.

What if the parent terminates without querying. In such a case, the Zombie child process is treated as an 'Orphan' process. Immediately, the father of all processes—`init`—adopts the Orphaned process. Next, as a responsible parent, `init` queries the process table, as a result of which, the child process entry is eliminated from the process table.

+   (b) Parent terminates earlier than the child

Since every parent process is launched from the Linux shell, the parent of the parent is the `shell` process. When our parent process terminates, the `shell` queries the process table. Thus a proper cleanup happens for