```
01 #include <thread>
02 #include <iostream>
03 #include <mutex>
04
05 using namespace std;
06
07 int accounts[2];
08 mutex locks[2];
09
10 void thread_function(int id) { // id is 0 or 1
11 // We transfer money from our account to the other account.
12 int amount = (id + 2) * 10;
13 lock_guard<mutex> this_lock(locks[id]);
14 lock_guard<mutex> that_lock(locks[1-id]);
15 accounts[id] -= amount;
16 accounts[1-id] += amount;
17 cout << "Thread " << id << " transferred $" << amount
18 << " from account " << id << " to account " << 1-id << endl;
19 }
20
21 int main(void) {
22 const size_t thread_size = 2;
23 thread threads[thread_size];
24
25 for (size_t i = 0; i < 2; i++)
26 accounts[i] = 100;
27 for (size_t i = 0; i < 2; i++)
28 cout << "Account " << i << " has $" << accounts[i] << endl;
29
30 for (size_t i = 0; i < thread_size; i++)
31 threads[i] = thread(thread_function, i);
32
33 for (size_t i = 0; i < thread_size; i++)
34 threads[i].join();
35 // Wait until threads are complete before main() continues
36
37 for (size_t i = 0; i < 2; i++)
38 cout << "Account " << i << " has $" << accounts[i] << endl;
39 return 0;
40 }
```