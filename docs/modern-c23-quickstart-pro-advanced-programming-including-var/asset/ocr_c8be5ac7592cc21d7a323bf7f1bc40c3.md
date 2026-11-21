```
}
}
int main() {
    const int num_producers = 2;
    const int num_consumers = 2;
    const int items_per_producer = 5;
    // Create producer threads
    std::vector producers;
    for (int i = 0; i < num_producers; ++i) {
        producers.emplace_back(producer, i, items_per_producer);
    }
    // Create consumer threads
    std::vector consumers;
    for (int i = 0; i < num_consumers; ++i) {
```