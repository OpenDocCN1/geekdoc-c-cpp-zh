It should be noted that the while(true) logic in both the insert and erase methods raises the possibility of starvation. A thread discovering changes during the validation process may – although unlikely – repeat this cycle forever.

This can be an issue in high-contention scenarios, where a large number of threads attempt modifications in a relatively small part of a list. If this is known beforehand, the fine-grain lock approach of the previous section would be a preferable design choice. An alternative could also be to impose a back-off time period, where a thread has to wait before attempting the list traversal again. This is similar to the back-off (exponential or otherwise) techniques employed by communication protocols such as the Internet Protocol. This can be easily incorporated by pairing the if statement of line 84 with an else block.

# 4.2.2.4 List using lazy synchronization

The optimistic synchronization list solves the problems associated with the fine-grained one, but introduces a new one: the list has to be traversed again just to verify that nothing has changed since the nodes were locked. And the process could be repeated multiple times if it happens that other threads modified the nodes we need to lock.

We could reduce the number of traversals which could be costly if the list is long, if we knew at the moment of locking that the nodes have been modified or dropped from the list. The former we can check just by seeing if curr is still pointed to by *prev. The latter we could check if we had a flag that indicated that the node(s) has been removed.

This is the principle behind the operation of the lazy synchronized list: by introducing a Boolean flag to the node structure, we can track its state even after it has been dropped from the list:

Listing 4.14: The Node structure for a list container using lazy synchronization.

```
// File : list_lazy.hpp

template < class W > class Node
{
public:
    W data;
    size_t key;
    std::shared_ptr< Node < W > > next;
    bool marked; // true if node is removed
    std::mutex lck;
    Node () : marked(false), next(nullptr) {};
}
```

And as a consequence, we can simplify the validate procedure to the following:

Listing 4.15: The validate method of a lazy-synchronized list.

```
// File : list_lazy.hpp

template < class T > bool list_lazy < T >::validate (std::shared_ptr< Node < T > > prev, std::shared_ptr< Node < T > > curr)
{
```