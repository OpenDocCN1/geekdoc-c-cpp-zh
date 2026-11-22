the same analysis, simply as separate instruction streams. The essence of the work segment is that the computation is synchronised before and after each segment. That is to say all the work in a segment must be completed before the next segment can begin. The time $t_i$ to execute a work segment is therefore the sum of the time to execute the longest of the instruction streams plus the time to synchronise the multiple instruction streams: that is to say, from equation (1.16)

```
$t_i = r_\infty^{-1}(s_i/E_i + s_{12})$ (5.9)
```

where $s_i$ is the number of floating-point operations between pairs of numbers in the $i$th work segment, subsequently called the amount of work in the segment, or the grain of the segment; $E_i$ is the efficiency, $E_p$ of process utilisation in the $i$th work segment (the subscript p is now dropped); $r_\infty$ is the asymptotic (or maximum possible) performance in Mflop/s as before; and $s_{12}$ is the synchronisation overhead measured in equivalent floating-point operations.

In equation (5.9) the value of both $r_\infty$ and $s_{12}$ will depend on the number of instruction streams or processors used. For example, if there are $p$ processors the $r_\infty$ in equation (5.9) is $p$ times the asymptotic performance of one processor. The value of $s_{12}$ also depends on the type of synchronisation and the efficiency of the software tools provided for synchronisation. Measured values of ($r_\infty$, $s_{12}$) for a variety of different cases are given for the CRAY X-MP in §2.2.6 (Hockney 1985a), for the DeneCor HEP in Chapter 3 (Hockney 1984a, 1985c, Hockney and Snelling 1984), and for the FPS-5000 in Currington and Hockney (1986).

Having established the timing for a work segment, we are now in a position to consider a MIMD program. In any MIMD program there will be a critical path, the time of execution of which is the time of execution of the whole program. In some cases the critical path is obvious (there may only be one path), and in other cases it may be very difficult to determine or even be data-dependent and therefore unknown until run time. However, to proceed further with a timing analysis we must assume that the critical path is known. The time $T$ for a MIMD algorithm is calculated by summing equation (5.9) for each work segment along the critical path, giving

```
$T = r_\infty^{-1}[s(\bar{E}) + s_{12}q]$ (5.10)
```

where $q$ is the number of work segments along the critical path of the algorithm, $s = \sum_{i=1}^q s_i$ is the total amount of work along the critical path and $\bar{E} = s / (\sum s_i / E_i)$ is the average efficiency of process utilisation along the critical path of the algorithm.

For algorithms that fit into the above computational model, we see that