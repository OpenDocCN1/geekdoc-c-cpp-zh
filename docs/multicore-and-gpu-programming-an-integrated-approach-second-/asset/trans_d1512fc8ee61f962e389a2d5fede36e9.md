

![](img/3bb2d26f75394d1c5a3c31f11b290faf_129_0.png)

两个理发师线程和两个顾客线程之间可能交互的序列图。图的右侧显示了在执行完所示的每条语句后，所使用的两个信号量的值和队列。

- 顾客必须获取将为他服务的理发师线程的 ID。
- 理发师必须获取他将要服务的顾客的 ID。

两种解决方案都要求将原始解决方案中的一些信号量替换为信号量数组，其元素数量与需要识别的线程数量相同。显然，更经济的解决方案是采用第一种方法，即拥有两个元素的数组，每个理发师一个。

为了让顾客能够获取理发师的 ID，我们需要建立一个缓冲区，用于存放可用理发师的 ID。在这方面，解决方案的这部分必须遵循生产者–消费者模式。这种模式应用的情境中有一个变通之处：如果存放 ID 的缓冲区大小与 ID 数量一样大，理发师（生产者）不必等待缓冲区中出现可用空位。从理发师的角度来看，缓冲区是无限的，因此相关的计数信号量可以被消除！解决方案的基本部分在清单 3.17 中所示。

清单 3.17：理发店问题的一个公平解决方案。每个顾客收集将为他服务的理发师的 ID，并通过它使用一组特定于该理发师的信号量。

```cpp
// File: fairBarber.cpp
#include <boost/make_shared.hpp>
// ...
void concurPrint(int cID, int bID) {
    static mutex l;
    l.lock();
    cout << "Customer " << cID << " is being serviced by barber " <<
         bID << endl;
    l.unlock();
}
//
class Barber {
private:
    int ID;
    static semaphore *barberReady;
    // static boost::shared_ptr<semaphore[]> customerReady;
    static boost::shared_ptr<semaphore[]> customerReady;
    static boost::shared_ptr<semaphore[]> barberDone;

    static mutex l1;
    static semaphore customersLeft;
    static boost::shared_ptr<int[]> buffer;
    static int in;
    static int numBarbers;
public:
    void initClass(int numB, int numC, semaphore *r, boost::shared_ptr<semaphore[]> &c, boost::shared_ptr<semaphore[]> &d, boost::shared_ptr<int[]> &b);
    Barber(int i) : ID(i) {}
    virtual void operator()() {
    };
    // ...
    void Barber::initClass(int numB, int numC, semaphore *r, boost::shared_ptr<semaphore[]> &c, boost::shared_ptr<semaphore[]> &d, boost::shared_ptr<int[]> &b) {
        barberReady = r;
        customersLeft = numC;
        customerReady = c;
        barberDone = d;
        buffer = b;
        numBarbers = numB;
    }
    void Barber::operator()() {
        while (1) {
            if (customersLeft.try_acquire()) {
                l1.lock();
                buffer[in] = ID;
                in = (in + 1) % numBarbers;
                l1.unlock();
                barberReady->release(); // signal availability
                customerReady[ID].acquire(); // wait for customer to be seated
                barberDone[ID].release(); // signal that hair is done
            }
        }
    }
}

// ---------------------------------
class Customer {
private:
    int ID;
    static semaphore *barberReady;
    static boost::shared_ptr<semaphore[]> customerReady;
    static boost::shared_ptr<semaphore[]> barberDone;
    static semaphore waitChair;
    static semaphore barberChair;
    static mutex l2;
    static boost::shared_ptr<int[]> buffer;
    static int num;
    static semaphore barbers;
    static semaphore numProducts;
public:
    static void initClass(int numB, semaphore *r, boost::shared_ptr<semaphore[]> &c, boost::shared_ptr<semaphore[]> &d, boost::shared_ptr<int[]> &b);
    Customer(int i) : ID(i) {}
    void operator()();
};
// ---------------------------------
semaphore Customer::waitChair(NUMCHAIRS);
void
Customer::initClass(int numB, semaphore *r, boost::shared_ptr<semaphore[]> &c, boost::shared_ptr<semaphore[]> &d, boost::shared_ptr<int[]> &b) {
    barberReady = r;
    customerReady = c;
    barberDone = d;
    buffer = b;
    numBarbers = numB;
    barberChair.release(numB);
}
// ---------------------------------
void Customer::operator()() {
    waitChair.acquire(); // wait for a chair
    barberReady->acquire(); // wait for a barber to be ready
    l2.lock();
    int bID =
        num++ % numBarbers;
    l2.unlock();
    waitChair.release(); // get up from the chair
    barberChair.acquire(); // wait for an available barber chair
    customerReady[bID].release(); // signal that customer is ready
    concurPrint(ID, bID);
    barberDone[bID].acquire(); // wait for barber to finish haircut
    barberChair.release(); // get up from barber's chair
}

int main(int argc, char *argv[]) {
    if (argc == 1) {
        cerr << "Usage: " << argv[0] << " #barbers #customers\n";
        exit(1);
    }
    int N = atoi(argv[1]);
    int M = atoi(argv[2]);
    boost::shared_ptr<int[]> buffer(new int[N]);
    semaphore barberReady;
    boost::shared_ptr<semaphore[]> customerReady(new semaphore[N]);
    boost::shared_ptr<semaphore[]> barberDone(new semaphore[N]);
    Barber::initClass(N, M, &barberReady, customerReady, barberDone, \
                      buffer);
    Customer::initClass(N, &barberReady, customerReady, barberDone, \
                        buffer);
    unique_ptr<thread> thr[N+M];
    shared_ptr<Barber> b[N];
    shared_ptr<Customer> c[M];
    for (int i = 0; i < N; i++) {
        b[i] = make_shared<Barber>(i);
        thr[i] = make_unique<thread>(ref(*b[i]));
    }
    for (int i = 0; i < M; i++) {
        c[i] = make_shared<Customer>(i);
        thr[N+i] = make_unique<thread>(ref(*c[i]));
    }
    for (int i = 0; i < N+M; i++)
        thr[i]->join();
    return 0;
}
```

清单 3.17 解决方案的关键点如下：

- 代码所需的动态数组由 `unique_ptr` 和 `shared_ptr` 对象管理，遵循 RAII 原则。对于处理指向数组的共享指针，我们使用 `Boost`<sup>7</sup> 库的 `boost::shared_ptr` 类模板（第 112、115 和 116 行），因为 C++ 标准对该特性的支持已被推迟到 C++20（在撰写本文时不可用）。

- 每个理发师都与两个信号量数组 customerReady 和 barberDone 中的一个元素相关联，分别定义在第 115 和 116 行。

- waitChair 和 barberChair 信号量用于保持场景的模拟（例如，顾客在理发师椅子可用前先坐在椅子上），并且仅供顾客使用。barberChair 在第 85 行相应地初始化。

- 与本章之前的解决方案一样，两种线程之间共享的数据在 main() 中分配，并作为参数传递给初始化两个类数据成员的方法（第 110–119 行）。

- 设置了一个缓冲区来存放可用的理发师 ID。顾客线程以类似于生产者–消费者的设置提取 ID。唯一缺少的是 slotsAvail 信号量的等价物，因为缓冲区大小与理发师数量相同；因此，总会有可用空位。“生产者”–理发师部分在第 46–50 行，“消费者”–顾客部分在第 91–95 行。

- Customer 线程不执行任何循环，因此终止责任在于 Barber 线程。为了便于此功能，customersLeft 信号量在第 35 行初始化为顾客数量，并在 Barber::operator() 方法的第 45 行递减/测试。

- 最后但同样重要的是，第 5–10 行定义了 concurPrint 函数，该函数通过将 cout 对象的使用仅限于临界区内来生成不混乱的控制台输出。

## 3.7.4 读者–写者

读者–写者问题在任何共享资源同时被试图修改它的线程和试图读取它的线程访问时都会出现。在其最简单的形式中，该问题由以下两个条件控制：

- 每个写者在修改资源时必须独占访问资源。所有其他线程（包括读者）都被阻塞。
- 如果读者正在访问资源，其他读者也可以这样做。显然，遵循前一条件，当读者正在访问资源时，写者线程不能访问资源。

这两条规则使我们能够保持资源处于一致状态，避免竞争条件和错误更改。然而，它们没有指定的是线程被允许访问资源的顺序。

是否应该给予某一种线程优先权？优先权伴随着饥饿的危险，但在某些情况下，优先权可能是应用程序的要求。解决这个问题的关键是管理试图访问资源的线程队列。

解决线程排序问题的三种不同可能性将在以下各节中分析。

