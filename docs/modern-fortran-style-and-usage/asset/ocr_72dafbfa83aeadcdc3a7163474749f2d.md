Pay attention to several particular details: Coarrays can be allocatable, as the array coarray seed values is. In this case, however, the codimension is specified using the deferred-shape notation: a colon. When allocating such entities, an asterisk in brackets must be specified:

```
allocate (integer :: seed_values(seed_size)[*], & stat=alloc_stat)
```

Moreover, when referencing an entire array coarray, a colon in parentheses must be included as was done here in the program:

```
seed_values(:) = image_number
```

The simplicity of this notation is significant. The following single statement showing inter-image communication replaces the calls to MPI_send and MPI_recv in the MPI program:

```
random_neighbor[neighbor] = random_mine
```