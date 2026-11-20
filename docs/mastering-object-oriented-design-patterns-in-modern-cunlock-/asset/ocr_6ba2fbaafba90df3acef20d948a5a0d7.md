```
```cpp
double compute_initial(double x) {
    return std::sqrt(x);
}

double compute_dependent(double x, double intermediate) {
    return x * intermediate;
}

int main() {
    double x = 144.0;
    auto future1 = std::async(std::launch::async, compute_initial, x);
    auto future2 = std::async(std::launch::async, [&x](std::future<double> f) {
        double intermediate = f.get();
        return compute_dependent(x, intermediate);
    }, std::move(future1));

    std::cout << "Result: " << future2.get() << std::endl;
    return 0;
}
```
```

This example illustrates how dependent tasks can execute concurrently with minimal serial bottlenecks. The chaining pattern through futures ensures that while tasks are related, they maintain a level of independence that exploits parallelism without compromising correctness.

A crucial aspect to mastering task parallelism is the identification and mitigation of common pitfalls. Excessively high task granularity may lead to over-subscription of the system's threading resources, while too fine a granularity can result in significant overhead due to queue management and context switching. Profiling tools, such as high-resolution clocks and hardware performance counters, are indispensable in identifying the optimal task size. Programmers should instrument their code to capture metrics on task creation, scheduling latency, and execution time, then adjust task granularity accordingly.

Another consideration is the potential for contention when multiple tasks access shared resources. Although task parallelism emphasizes independent work units, aggregated results or shared data structures often necessitate synchronization. Advanced techniques such as lock-free or wait-free algorithms can mitigate contention. Using thread-local storage for temporary results and consolidating writes to shared memory during controlled synchronization windows are strategies that can reduce the performance impact of these critical sections.