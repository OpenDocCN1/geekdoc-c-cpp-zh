```
```cpp
std::this_thread::sleep_for(std::chrono::milliseconds(100)); //
Simulate work
{
    std::unique_lock lock(mtx);

    data_queue.push(i + producer_id * 100); // Produce data

    std::cout << "Producer " << producer_id << " produced: " << i +
    producer_id * 100 << "\n";

}
cv.notify_one(); // Notify one consumer
}
```
```

```
```cpp
{
    std::unique_lock lock(mtx);

    done = true; // Signal that production is done

}
```
```