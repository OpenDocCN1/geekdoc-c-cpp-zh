# Gaia Memory Management

Run the command `free -m`. Some sample output is provided:

```
[Expert@gw-34149f:0]# free -m
              total        used        free      shared  buff/cache   available
Mem:        11894      1126       9699         4        1068       10034
Swap:        8189         0        8189
```

Figure 4-41: Viewing Gaia Memory Statistics with free -m

Let's discuss this output in detail; the first number on the second line (11894 in our sample output) is the total amount of RAM installed in the firewall, or at least how much that is recognized by the operating system. The second number (1126) is the total amount of RAM consumed for all purposes, including actual execution of code and buffering and caching. `Free` (9699) indicates how much memory is not used at all for any purpose. `shared` is usually a negligibly small number. `buff/cache` indicates RAM that is allocated for caching and buffering of disk I/O operations. The RAM allocated to both buffering and caching is not being used for actual execution of code, and could mostly be freed and reallocated at any moment if more RAM was needed for code execution. The final number listed under `available` (10034) shows the true amount of memory available for code execution, which may involve partially reclaiming memory currently in use for buffering and caching. It is roughly the value indicated by `free`, plus the portion of `buff/cache` that could be "given up" if needed for code execution.

Ideally, the third line of the free command output is reporting zero for swap used as shown the previous screenshot. If this value is nonzero, this indicates that the firewall is (or was) low on free RAM memory at one point and had to page at least a portion of the system memory allocated for processes out to disk. The larger this "swap used" number the bigger the performance hit. This use of virtual memory due to a lack of RAM can be highly destructive to firewall performance, and should be avoided if at all possible.