
当由多个线程同时访问时。

- 依赖测试来发现数据竞争和死锁。
- 内存分配和释放问题。当内存在一个线程中分配并在另一个线程中释放时，可能会出现这些问题；不正确的同步可能导致内存仍在被访问时被释放。

本节余下部分将详细探讨其中的一些问题。

## 死锁

传统上，通过使冲突的竞争窗口互斥来消除竞争条件，这样一旦临界区开始执行，在前一个线程退出临界区之前，就没有其他线程可以执行。例如，储蓄账户竞争条件可以通过将账户余额查询和取款合并为单个原子事务来消除。

但是，同步原语的不正确使用可能导致*死锁*。当两个或多个控制流相互阻塞，以至于没有一个能继续执行时，就会发生死锁。特别是，死锁源于并发执行流的循环，其中循环中的每个流都已获取一个同步对象，导致循环中后续流的挂起。

以下程序说明了死锁的概念。这段代码生成固定数量的线程；每个线程修改一个值，然后读取它。共享数据值由每个线程的一个锁保护（`thread_size`），尽管通常一个就足够了。每个线程在访问值之前必须获取两个锁。如果一个线程首先获取锁 0，而第二个线程获取锁 1，程序将发生死锁。

单击此处查看代码图像

```
01 #include <iostream>
02 #include <thread>
03 #include <mutex>
04
05 using namespace std;
06
07 int shared_data = 0;
08 mutex *locks = NULL;
09 int thread_size;
10
11 void thread_function(int id) {
12   if (id % 2)
13     for (int i = 0; i < thread_size; i++)
14       locks[i].lock();
15   else
16     for (int i = thread_size - 1; i >= 0; i--)
17       locks[i].lock();
18
19   shared_data = id;
20   cout << "Thread " << id << " set data to " << id << endl;
21
22   if (id % 2)
23     for (int i = thread_size - 1; i >= 0; i--)
24       locks[i].unlock();
25   else
26     for (int i = 0; i < thread_size; i++)
27       locks[i].unlock();
28   }
29
30 int main(int argc, char* argv[]) {
31   thread_size = atoi(argv[1]);
32
33   thread* threads = new thread[thread_size];
34   locks = new mutex[thread_size];
35
36   for (int i = 0; i < thread_size; i++)
37     threads[i] = thread(thread_function, i);
38
39   for (int i = 0; i < thread_size; i++)
40     threads[i].join();
41   // Wait until threads are complete before main() continues
42   delete[] locks;
43   delete[] threads;
44
45   return 0;
46 }
```

以下是在使用五个线程运行前面代码时的示例输出。在这种情况下，仅允许一个线程完成后，程序就发生了死锁。

线程 0 将数据设置为 0

可以通过让每个线程以相同的顺序获取锁来消除死锁的可能性。无论创建多少个线程，此程序都不会发生死锁：

单击此处查看代码图像

```
01 void thread_function(int id) {
02     for (int i = 0; i < thread_size; i++)
03         locks[i].lock();
04
05     shared_data = id;
06     cout << "Thread " << id << " set data to " << id << endl;
07
08     for (int i = thread_size - 1; i >= 0; i--)
09         locks[i].unlock();
10 }
```

以下是使用五个线程运行此程序时的示例输出：

线程 0 将数据设置为 0
线程 4 将数据设置为 4
线程 2 将数据设置为 2
线程 3 将数据设置为 3
线程 1 将数据设置为 1

示例 7.1 中的代码表示两个银行账户，它们可以相互接受现金转账。一个线程将资金从第一个账户转移到第二个账户，另一个线程将资金从第二个账户转移到第一个账户。

## 示例 7.1. 由不正确的锁定顺序导致的死锁

单击此处查看代码图像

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
11     // We transfer money from our account to the other account.
12     int amount = (id + 2) * 10;
13     lock_guard<mutex> this_lock(locks[id]);
14     lock_guard<mutex> that_lock(locks[!id]);
15     accounts[id] -= amount;
16     accounts[!id] += amount;
17     cout << "Thread " << id << " transferred $" << amount
18         << " from account " << id << " to account " << !id << endl;
19 }
20
21 int main(void) {
22     const size_t thread_size = 2;
23     thread threads[thread_size];
24
25     for (size_t i = 0; i < 2; i++)
26         accounts[i] = 100;
27     for (size_t i = 0; i < 2; i++)
28         cout << "Account " << i << " has $" << accounts[i] << endl;
29
30     for (size_t i = 0; i < thread_size; i++)
31         threads[i] = thread(thread_function, i);
32
33     for (size_t i = 0; i < thread_size; i++)
34         threads[i].join();
35     // Wait until threads are complete before main() continues
36
37     for (size_t i = 0; i < 2; i++)
38         cout << "Account " << i << " has $" << accounts[i] << endl;
39
40     return 0;
}
```

该程序通常会完成其转账，第一个账户的净余额为 110 美元，第二个账户的净余额为 90 美元。但是，当线程 1 锁定第一个互斥量且线程 0 锁定第二个互斥量时，程序可能会发生死锁。然后线程 1 必须阻塞，直到线程 0 的互斥量被释放，而线程 0 必须阻塞，直到线程 1 的互斥量被释放。因为两者都不可能，程序将发生死锁。

为缓解此问题，应以一致的顺序锁定账户，如以下代码所示：

单击此处查看代码图像

```
void thread_function(int id) { // id is 0 or 1
  // We transfer money from our account to the other account.
  int amount = (id + 2) * 10;
  int lo_id = id;
  int hi_id = !id;
  if (lo_id > hi_id) {
    int tmp = lo_id;
    lo_id = hi_id;
    hi_id = tmp;
  }
  // now lo_id < hi_id
  lock_guard<mutex> this_lock(locks[lo_id]);
  lock_guard<mutex> that_lock(locks[hi_id]);
  accounts[id] -= amount;
  accounts[id] += amount;
  cout << "Thread " << id << " transferred $" << amount
       << " from account " << id << " to account " << !id << endl;
}
```

在此解决方案中，比较两个账户的 ID，较低的 ID 会明确在较高的 ID 之前被锁定。因此，无论哪个账户是资金的给予者或接收者，每个线程都会在第二个互斥量之前锁定第一个互斥量。

如果线程 1 不是最后完成运行的线程，示例 7.2 中对 thread_function() 的修改会导致死锁。这是因为线程 1 永远不会实际解锁其互斥量，使其他线程无法获取它。

## 示例 7.2. 由未释放锁导致的死锁

单击此处查看代码图像

```
void thread_function(int id) {
  shared_lock lock();
  shared_data = id;
  cout << "Thread " << id << ": set shared value to "
       << shared_data << endl;
  // do other stuff
  cout << "Thread " << id << " has shared value as "
       << shared_data << endl;
  if (id == 1) shared_lock.unlock();
}
```

死锁导致的一个明显安全漏洞是拒绝服务。2004 年 8 月，Apache 软件基金会报告了 Apache HTTP Server 2.0.48 及更早版本中存在此类漏洞（参见 US-CERT 漏洞通告 VU#1321107）。此漏洞源于死锁的子进程可能持有 accept 互斥量，从而阻止对特定网络套接字的未来连接。

死锁显然是不可取的，但死锁或任何其他竞争条件是攻击者可以利用的东西吗？未打补丁的 Apache 服务器可能运行多年而不出现死锁。然而，像所有数据竞争一样，死锁行为对环境状态敏感，而不仅仅是对程序输入敏感。特别是，死锁（和其他数据竞争）可能对以下内容敏感：

- 处理器速度
- 进程或线程调度算法的变化
- 执行时施加的不同内存约束
- 任何能够中断程序执行的异步事件
- 其他并发执行进程的状态
