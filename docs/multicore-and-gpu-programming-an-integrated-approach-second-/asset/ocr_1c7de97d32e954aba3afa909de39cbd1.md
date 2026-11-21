```
```cpp
unique_ptr<MandelResult[]> r = make_unique<MandelResult[]>
[1]>>2numCores); // preallocated result items
for(int i=0; i<2*numCores; i++)
r[i].init(0,0);
// populate the two queues with the preallocated objects
shared_ptr< QueueMonitor<MandelWorkItem > > inque =
make_shared< QueueMonitor<MandelWorkItem > > (2*numCores)
.w.get();
shared_ptr< QueueMonitor<MandelResult > > outque =
make_shared< QueueMonitor<MandelResult > > (2*numCores)
.get());
unique_ptr< thread > thr[numCores];
unique_ptr< WorkerThread > workFunc[numCores];
for(int i=0; i<numCores; i++)
{
workFunc[i] = make_unique< WorkerThread >(i, inque, outque
);
thr[i] = make_unique< thread >(ref(*workFunc[i]));
}
// one loop for sending and recv messages
bool endOfWork=false;
int numWorkerThreads = numCores;
int assigned=0;
while (1)
{
// receiving part
if( !endOfWork && assigned != numCores )
{
MandelWorkItem *w = inque->reserve();
MPI_Recv( w, 1, MandelWorkItem::type, 0, MPI_ANY_TAG
, MPI_COMM_WORLD, &status); // get a new work
item
int tag = status.MPI_TAG;
if (tag == ENDTAG)
{
for(int i=0; i<numCores; i++)
inque->enqueue(NULL);
endOfWork=true;
}
else
{
inque->enqueue(w);
assigned++;
}
// sending part
MandelResult *res;
if(outque->availableItems() > 0)
```
```