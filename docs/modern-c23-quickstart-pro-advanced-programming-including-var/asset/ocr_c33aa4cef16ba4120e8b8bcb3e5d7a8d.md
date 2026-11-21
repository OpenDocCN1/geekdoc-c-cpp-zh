```
}
}
// Shutdown the thread pool
void ThreadPool::shutdown() {
{
std::unique_lock lock(queue_mutex);
stop = true; // Set the stop flag to true
}
cv.notify_all(); // Notify all worker threads to finish
for (std::thread &worker : workers) {
if (worker.joinable()) {
worker.join(); // Join each worker thread
}
}
```