```
std::mutex mutex;
std::condition_variable cv;

bool is_ping = true; // globally shared state

auto ping = [&] () -> void {
  while (true) {

    // wait to be signaled
    std::unique_lock<std::mutex> unique_lock(mutex);
    cv.wait(unique_lock, [&](){return is_ping;});

    // print "ping" to the command line
    std::this_thread::sleep_for(1s);
    std::cout << "ping" << std::endl;

    // alter state and notify other thread
    is_ping = !is_ping;
    cv.notify_one();
  }
}

auto pong = [&] () -> void {
  while (true) {

    // wait to be signaled
    std::unique_lock<std::mutex> unique_lock(mutex);
    cv.wait(unique_lock, [&](){return !is_ping;});

    // print "pong" to the command line
    std::this_thread::sleep_for(1s);
    std::cout << "pong" << std::endl;

    // alter state and notify other thread
    is_ping = !is_ping;
    cv.notify_one();
  }
}

std::thread ping_thread(ping);
std::thread pong_thread(pong);
ping_thread.join();
pong_thread.join();
}
```

Listing 4.18: Playing ping pong with condition variables.

# ONE-SHOT SYNCHRONIZATION USING FUTURES AND PROMISES

Condition variables are useful in case many threads perform non-trivial, or repetitive synchronization patterns. An example for the latter is our ping pong application where two threads reuse one condition