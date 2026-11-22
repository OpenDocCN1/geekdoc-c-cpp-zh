Instead, I did the following setup to enable running **Rmpi**, making use of a file **Rprofile** that comes with the **Rmpi** package for this purpose:

```
$ mkdir ~/MyRmpi
$ cd ~/MyRmpi
$ make copy of R
$ cp /usr/bin/R Rmpi
$ make it runnable
$ chmod u+x Rmpi
# edit my shell startup file (not shown):
# place Rmpi file in my execution path
# add /home/matloff/Pub/MPICH/lib
# to LD_LIBRARY_PATH
# edit Rmpi file (not shown):
# after "export R_HOME", insert
R_PROFILE=/home/matloff/matloff/MyRmpi/Rprofile;
$ export R_PROFILE
$ cp ~/Pub/Rlib/Rmpi/Rprofile .
# edit Rprofile (not shown):
# insert at top
# ".libPaths( "/home/matloff/Pub/Rlib" )"
# test:
# set up to run all processes on local machine
$ echo "localhost" > hosts
# run MPI on the Rmpi file , with 3 processes
$ mpiexec -f hosts -n 3 Rmpi --no-save -q
# R now running, with Rmpi loaded, mgr and 2 wrks
> mpi.comm.size() # number of processes, should be 3
have the 2 workers run sum(), one on 1:3 and
# the other on 4:5
> mpi.apply(list(1:3, 4:5),sum) # should print 6, 9
```

# 8.5 Example: Pipelined Method for Finding Primes

A common example of parallel algorithms consists of finding prime numbers. The connection to data science is not strong—though examples exist in experimental design and cryptography—but the utter simplicity of the operation makes it an excellent way to introduce **Rmpi**. We will take a pipelined approach.