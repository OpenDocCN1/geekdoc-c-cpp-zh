```
done = true;

lock.unlock();

cv.notify_one(); // Notify the consumer that production is finished

}

void consumer() {

while (true) {

std::unique_lock lock(mtx);

cv.wait(lock, [] { return !data_queue.empty() || done; }); // Wait for data or done signal

while (!data_queue.empty()) {

int data = data_queue.front();

data_queue.pop();

std::cout << "Consumed: " << data << "\n";

}
```