distribution, minimize idle threads, and prevent starvation. Consider the following minimal thread pool implementation that employs a condition variable in concert with a task queue:

```
#include <vector>
#include <queue>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <functional>
#include <atomic>

class ThreadPool {
public:
    ThreadPool(std::size_t numThreads)
        : stopFlag(false)
    {
        for(std::size_t i = 0; i < numThreads; ++i) {
            workers.emplace_back([this] {
                while (true) {
                    std::function<void()> task;
                    {
                        std::unique_lock<std::mutex> lock(queueMutex);
                        condition.wait(lock, [this]{
                            return stopFlag.load() || !tasks.empty();
                        });
                        if(stopFlag.load() && tasks.empty())
                            return;
                        task = std::move(tasks.front());
                        tasks.pop();
                    }
                    task();
                }
            });
        }
    }

    ~ThreadPool() {
        stopFlag.store(true);
        condition.notify_all();
        for(auto &worker: workers)
            worker.join();
    }
```