would be a common and “nonexceptional” event, I would have returned a
bool instead.

# Section 42.3.4

# Condition Variables

1235

The roughly equivalent modification to put() would be to wait for the
consumer to make inroads into a long queue, but not for too long a time:

```
template<typename T>

void Sync_queue::put(T val, steady_clock::duration d, int n)
{

    unique_lock<mutex> lck(mtx);

    bool not_full = cond.wait_for(lck,d,[this]{ return q.size()<n; });

    if (not_full) {

        q.push_back(val);

        cond.notify_one();

    }

    else {

        cond.notify_all();

        throw system_error{"Sync_queue: put() timeout"};

    }

}
```