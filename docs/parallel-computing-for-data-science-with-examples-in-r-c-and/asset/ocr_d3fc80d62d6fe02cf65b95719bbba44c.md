```
# with serprime() below
# the argument "msgsize" controls the chunk size in
# communication from the manager to the first worker,
# node 1
```

```
# manager code
primepipe <- function(n, divisors , msgsize) {
# supply the workers with the functions they need
mpi.bcast. Robi2Slave(dowork)
mpi.bcast. Robi2Slave(dosieve)
# start workers , instructing them to each
# run dowork():
# note nonblocking call
mpi.bcast.cmd(dowork,n,divisors ,msgsize)
# remove the evens right away
odds <- seq(from=3,to=n,by=2)
nodd <- length(odds)
# send odds to node 1, in chunks
startmsg <- seq(from=1,to=nodd,by=msgsize)
for (s in startmsg) {
rng <- s:min(s+msgsize -1,nodd)
# only one message type, 0
mpi.send.Robj(odds[rng] , tag=0, dest=1)
}
# send end-data sentinel , chosen to be NA
mpi.send.Robj(NA,tag=0,dest=1)
# wait for and receive results from last node,
# and return the result;
# don't forget the 2, the first prime
# ID of last process
lastnode <- mpi.comm.size()-1
c(2,mpi.recv.Robj(tag=0,source=lastnode))
}
```

```
# worker code
dowork <- function(n,divisors , msgsize) {
me <- mpi.comm.rank()
# which chunk of "divisors" is mine?
lastnode <- mpi.comm.size()-1
ld <- length(divisors )
tmp <- floor(ld / lastnode)
mystart <- (me-1) * tmp + 1
```