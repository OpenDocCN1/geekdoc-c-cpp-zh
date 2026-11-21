# # D.1 Mapping from MPI C to Boost.MPI

Table D.1 lists the most commonly used MPI functions and constants and their respective Boost.MPI counterparts. Only a subset of MPI functions are available through the Boost.MPI classes, but a program is allowed to have a mix of Boost.MPI methods and MPI C calls.

# Table D.1 MPI functions and constants and their Boost.MPI counterparts.

| MPI | Boost.MPI |
|---|---|
| \multicolumn{2}{c}{Various functions} |
| MPI_Abort | environment::abort |
| MPI_Comm_size | communicator::size |
| MPI_Comm_rank | communicator::rank |
| MPI_Finalize | called by environment destructor |
| MPI_Init | called by environment constructor |
| \multicolumn{2}{c}{Point-to-point communications} |
| MPI_Bsend | N/A |
| MPI_Buffer_attach | N/A |
| MPI_Buffer_detach | N/A |
| MPI_Get_count | status::count |
| MPI_Ibsend | N/A |
| MPI_Iprobe | communicator::iprobe |
| MPI_Irsend | N/A |
| MPI_Isend | communicator::isend |
| MPI_Issend | N/A |
| MPI_Irecv | communicator::irecv |
| MPI_Probe | communicator::iprobe |
| MPI_Recv | communicator::recv |
| MPI_Rsend | N/A |
| MPI_Send | communicator::send |
| MPI_Ssend | N/A |
| MPI_Test | request::test |
| \multicolumn{2}{c}{continued on next page} |