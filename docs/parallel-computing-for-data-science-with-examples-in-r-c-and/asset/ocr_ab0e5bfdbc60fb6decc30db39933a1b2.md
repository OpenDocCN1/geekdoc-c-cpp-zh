```
length(cls)
```

prints out 4.

We can also run snow on a physical cluster of machines, i.e., several machines connected via a network. Calling the above function initcls() arranges this. In my department, for example, we have student lab machines named pc1, pc2 and so on, so for instance
cl2 <- initcls(c("pc28", "pc29"))

would set up a two-node snow run.

In any case, in the above default call to makeCluster(), communication between the manager and the workers is done via network sockets, even if we are on a multicore machine.

Now, let's take a closer look at mutoutpar(), first the call
clusterExport(cls, "lnks")

This sends our data matrix lnks to all the workers in cls.

An important point to note is that clusterExport() by default requires the transmitted data to be global in the manager's work space. It is then placed in the global work space of each worker (without any alternative option offered). To meet this requirement, I made lnks global back when I created this data in snowsim(), using the superassignment operator <<-:
lnks <<- matrix(sample(0:1, nr*nc), replace=TRUE),
nrow=nr)

The use of global variables is rather controversial in the software development world. In my book The Art of R Programming (NSP, 2011), I address some of the objections some programmers have to global variables, and argue that in many cases (especially in R), globals are the best (or least bad) solution.

In any case, here the structure of clusterExport() basically forces us to use globals. For the finicky, there is an option to use an R environment instead of the manager's global workspace. We could change the above call with mutoutpar(), for instance, to
clusterExport(cls, "lnks", envir=environment())

The R function environment() returns the current environment, meaning the context of code within mutoutpar(), in which lnks is a local variable. But even then the data would still be global at the workers.