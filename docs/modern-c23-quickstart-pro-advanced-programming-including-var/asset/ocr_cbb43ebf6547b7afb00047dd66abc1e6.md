```
std::condition_variable cv;

bool done = false;

void producer() {
    for (int i = 0; i < 10; ++i) {
        std::unique_lock lock(mtx);

        data_queue.push(i); // Produce data

        std::cout << "Produced: " << i << "\n";

        lock.unlock();

        cv.notify_one(); // Notify the consumer

        std::this_thread::sleep_for(std::chrono::milliseconds(100)); //
        Simulate work
    }

    // Signal that production is done

    std::unique_lock lock(mtx);
```