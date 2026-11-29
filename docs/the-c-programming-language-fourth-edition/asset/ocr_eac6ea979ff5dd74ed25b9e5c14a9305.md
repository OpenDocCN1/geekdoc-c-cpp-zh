```
// ... use m ...
}
}
```

To make this work, we need to add a second get() to Sync_queue:

```
template<typename T>
void Sync_queue::get(T& val, steady_clock::duration d)
ptg10564057
{
unique_lock<mutex> lck(mtx);
bool not_empty = cond.wait_for(lck,d,[this]{ return !q.empty(); });
if (not_empty) {
val=q.front();
q.pop_front();
}
else
throw system_error("Sync_queue: get() timeout");
}
```

When using a timeout, we need to consider what to do after the wait: did we get data or did we just time out? Actually, we don't really care about the timeout, but only whether the predicate (expressed in the lambda) is true or not, so that is what wait_for() returns. I chose to report the failure of a get() with a timeout by throwing an exception. Had I thought that timing out