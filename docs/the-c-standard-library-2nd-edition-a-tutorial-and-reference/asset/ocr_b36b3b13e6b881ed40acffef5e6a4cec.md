These days, using the multiprocessor hardware available almost everywhere, we can do better. We can at least try to run func1() and func2() in parallel so that the overall duration takes only the maximum of the duration of func1() and func2() plus processing the sum.
Here is a first program doing that:

```
```cpp
// concurrency/async1.cpp

#include <future>
#include <thread>
#include <chrono>
#include <random>
#include <iostream>
#include <exception>
using namespace std;

int doSomething (char c)
{
  // random-number generator (use c as seed to get different sequences)
  std::default_random_engine dre(c);
  std::uniform_int_distribution<int> id(10,1000);

  // loop to print character after a random period of time
  for (int i = 0; i<10; ++i) {
    this_thread::sleep_for(chrono::milliseconds(id(dre)));
    cout.put(c).flush();
  }

  return c;
}

int func1 ()
{
  return doSomething('.');
}

int func2 ()
{
  return doSomething('+');
}

int main()
{
  std::cout << "starting func1() in background"
            << " and func2() in foreground." << std::endl;
```
```