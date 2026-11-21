```
queue_lock_free_bounded (int ss = 100);
~queue_lock_free_bounded ();
queue_lock_free_bounded (queue_lock_free_bounded &&) = delete; // ->
delete the default copy constructor and copy assignment
queue_lock_free_bounded & operators (const queue_lock_free_bounded <-
&&) = delete;
};
// template < typename T > queue_lock_free_bounded < T >::->
template < typename T > queue_lock_free_bounded < T >::->
queue_lock_free_bounded (int ss)
{
store = new No < T >[ss];
storeSize = ss;
freeHead = 1; // unused nodes
freeTail = StoreSize - 1;
for (int i = 1; i < ss - 1; i++)
store[i].delNext = i + 1;
store[ss - 1].delNext = -1;

numfreetems.store (StoreSize - 2);
store[0].next = -1;
head = 0;
tail = 0;
}
// template < typename T > queue_lock_free_bounded < T >::->
template < typename T > queue_lock_free_bounded < T >::->
queue_lock_free_bounded ()
{
delete []store;
}
// template < typename T > bool queue_lock_free_bounded < T >::empty ()
template < typename T > bool queue_lock_free_bounded < T >::empty ()
{
return numitems == 0;
}
// template < typename T > int queue_lock_free_bounded < T >:size ()
template < typename T > int queue_lock_free_bounded < T >:size ()
{
return numitems;
}
```

The two internal queues are initialized in the constructor (lines 38–52), using –1 as a termination constant for the linked lists. The node structure is equipped with two “pointers” for each of the two lists (next and delNext), allowing the traversal of the two lists independently.

The exact memory layout corresponding to the code shown above is illustrated in Fig. 4.7.