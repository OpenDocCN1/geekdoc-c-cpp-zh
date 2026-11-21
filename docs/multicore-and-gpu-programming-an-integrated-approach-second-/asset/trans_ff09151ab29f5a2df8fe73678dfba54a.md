

```
38 buffer[in] = item; // store the item
39 in = (in + 1) % BUFFSIZE; // update the in index safely
40 i1.unlock();
41 resAvail->release(); // signal resource availability
42 }
43 }
44 ---------------------------------------
45 template<typename T>
46 class Consumer {
47 public:
48 int ID;
49 static semaphore * slotsAvail;
50 static semaphore * resAvail;
51 static mutex * i2;
52 static T& buffer;
53 static int out;
54 static semaphore *numProducts;
55 public:
56 static void (*consumer)(T t);
57 static void initClass(int numP, semaphore *s, semaphore *a, T* b, void (*cons)(T));
58 Consumer(int i) : ID(i) {};
59 void operator()();
60 };
61 ---------------------------------------
62 template<typename T> void Consumer<T>::initClass(int numP, semaphore *s, semaphore *a, T* b, void (*cons)(T)) {
63 numProducts = new semaphore(numP);
64 slotsAvail = s;
65 resAvail = a;
66 buffer = b;
67 consume = cons;
68 }
69 ---------------------------------------
70 template<typename T> void Consumer<T>::operator()() {
71 while (numProducts->try_acquire()) {
72 resAvail->acquire(); // wait for an available item
73 i2.lock();
74 T item = buffer[out]; // take the item out
75 out = (out + 1) % BUFFSIZE; // update the out index
76 i2.unlock();
77 slotsAvail->release(); // signal for a new empty slot
78 (*consumer)(item);
79 }
80 }
81 ---------------------------------------
82 template <> int (*Producer<int>::produce)() = NULL;
83 template <> void (*Consumer<int>::consume)(int) = NULL;
84 ...
85 int produce() {
86 // to be implemented
return 1;
}
//
//
void consume(int i) {
  // to be implemented
}
//
// int main(int argc, char *argv[]) {
if (argc == 1) {
  cerr << "Usage " << argv[0] << " #producers #consumers #iterations\n";
  exit(1);
}
int N = atoi(argv[1]);
int M = atoi(argv[2]);
int numP = atoi(argv[3]);
int* buffer = new int[BUFFSIZE];
unique_ptr<thread> thr[M+N];
semaphore avail(0);
semaphore buffSlots(BUFFSIZE);
Producer<int>::initClass(numP, &buffSlots, &avail, buffer, &cout);
Consumer<int>::initClass(numP, &buffSlots, &avail, buffer, &cout);
shared_ptr<Producer<int>> p[N];
shared_ptr<Consumer<int>> c[M];
for (int i = 0; i < N; i++) {
  p[i] = make_shared<Producer<int>>();
  thr[i] = make_unique<thread>(std::ref(*p[i]));
}
for (int i = 0; i < M; i++) {
  c[i] = make_shared<Consumer<int>>();
  thr[i+N] = make_unique<thread>(std::ref(*c[i]));
}
for (int i = 0; i < N; i++)
  thr[i]->join();
...
}
```

程序在清单 3.13 中通过提供生产者和消费者的数量以及迭代次数来运行，如下示例所示：

```
$ ./terminProdCons
Usage ./terminProdCons #producers #consumers #iterations

$ ./terminProdCons 3 4 1000
```

其关键点如下：

- 生产者（Producer）和消费者（Consumer）类都定义为泛型类型（模板），能够处理任何类型的资源。
- 类不变量（如信号量、缓冲区引用以及入口/出口索引）被声明为每个类的静态成员（第 11–16 行和第 49–54 行），并由 init() 静态方法初始化。后者在任何线程被创建之前调用（第 110–111 行），且在 main 函数分配完所有必要数据后调用。
- 与资源相关的部分，即处理项目的创建和消费，由两个函数完成，这些函数的指针作为参数传递给 init() 类方法。代码中实际使用的函数只是存根。
- avail 和 buffSlots 信号量在两个类之间共享，因此必须在类之外声明。相比之下，i1 和 i2 互斥量是类特定的，分别在第 13 行和第 51 行声明。
- C++ 中静态模板函数指针语法强制对第 82–83 行进行特例化。若要与另一种具体数据类型 T 一起使用，这些行中的 int 说明符必须替换为 T。
- 线程对象通过唯一指针数组进行管理（第 105 行）。由于生产者和消费者函子也通过指针管理，我们将它们的引用传递给线程构造函数，使用 std::ref（第 118 行和第 122 行）。

(b) 迭代次数在运行时确定。

在这种情况下，我们可以采用类似的安排：

```
... static volatile bool *exitflag; // declared as a pointer to allow sharing between classes ... void Producer<T>::run() { while (*exitflag == false) { ...
```

但另一个问题出现了：除非线程能够检查共享 exitFlag 的状态，否则它们无法终止。当检测到终止时，我们如何唤醒可能在信号量队列中阻塞的线程？取消线程阻塞需要递增相应的信号量，从而允许线程恢复执行。

对此项任务的一个明显选择是将其分配给检测到执行结束的第一个线程。在为简洁而部分展示的实现中，在清单 3.14 中，终止由 consume 函数触发，并由一个 Consumer 线程检测到，该线程随后将终止标志设置为 true（第 66 行）。

### 清单 3.14：当迭代次数未知时，n 生产者和 m 消费者问题的通用解决方案。为简洁起见，仅显示与清单 3.13不同的部分。

```
// File: terminProdCons2.cpp

template <typename T>
class Producer {
private:
    ...
    static volatile bool *exitFlag;

public:
    static T (*produce)();
    static void initClass(semaphore *s, semaphore *a, T *b, bool (*prod)());
    ...
    Producer<T>(int i) : ID(i) {}
    void operator()() {
    }
    // ...
};

template <typename T>
void Producer<T>::operator()() {
    while (*exitFlag == false) {
        T item = (*produce)();
        slotsAvail->acquire(); // wait for an empty slot in the buffer

        if (*exitFlag) return; // stop immediately on termination

        i1.lock();
        buffer[in] = item; // store the item
        in = (in + 1) % BUFFSIZE; // update the in index safely
        i1.unlock();
        resAvail->release(); // signal resource availability
    }
}
// ...

template <typename T>
class Consumer {
private:
    static volatile bool *exitFlag;

public:
    static bool (*consume)(T t);
    static void initClass(semaphore *s, semaphore *a, T *b, bool (*cons)(T), int N, int n, bool *exitFlag);
    Consumer<T>(int i) : ID(i) {}
    void operator()() {
    }
    // ...

...
template<typename T> void Consumer<T>::operator()() {
while (*exitFlag == false) {
resAvail->acquire(); // wait for an available item

if (*exitFlag) return; // stop immediately on termination

i2.lock();
T item = buffer[out]; // take the item out
out = (out + 1) % BUFFSIZE; // update the out index
i2.unlock();
slotsAvail->release(); // signal for a new empty slot

if (*consume(item)) break; // time to stop?
}

// only the thread initially detecting termination reaches here
*exitFlag = true;
resAvail->release(numConsumers - 1);
slotsAvail->release(numProducers);
}
...
int produce() {
// to be implemented
int aux = rand();
return aux;
}
...
bool consume(int i) {
// to be implemented
cout << "."; // just to show something is happening
if (item % 10 == 0) return true;
else return false;
}
...
int main(int argc, char *argv[]) {
bool exitFlag = false;
Producer<int>::initClass(&buffSlots, &avail, buffer, &produce, &exitFlag);
Consumer<int>::initClass(&buffSlots, &avail, buffer, &consume, M, N, &exitFlag);
...
}
```

清单 3.13 和 3.14 之间的其他关键区别如下：

- 检测到执行结束的线程（第 59 行）通过适当递增 resAvail 和 slotsAvail（第 64–65 行），确保两种类型的所有其他线程都能终止。
- 由于终止由 Consumer 线程执行，该类被初始化为包含 Consumer 和 Producer 线程的数量（第 87 行）。
- 声明为 volatile 的 *exitFlag* 布尔值在两种类型的线程之间共享，允许它们使用简单的 while(*exitFlag == false*) 循环控制语句终止（第 18 行和第 48 行）。
- 被唤醒的线程在继续与缓冲区交互之前立即检查终止条件（第 22 行和第 51 行）。这可以防止任何不良的副作用或开销。
- produce 函数（第 69–72 行）返回随机整数。一旦消费者取出 10 的倍数，消费者函数返回 true 以指示是时候停止了（第 78 行）。

### 3.7.2 使用消息进行终止

一种非常优雅的方法，也可以扩展到分布式内存应用程序，即传递终止消息。在我们的消费者-生产者设置中，我们可以将通过共享缓冲区交换的项目视为隐式消息。一个特殊的（即在应用程序上下文中无效的）项目（例如，在仅期望正数的应用程序中是一个负数，或者在消费者期望对象指针时是一个空指针）可以用来指示程序结束。作为示例，让我们假设生产者线程生成并将类的实例存入缓冲区：

```cpp
class Triangle3D {
public:
    float point1[3];
    float point2[3];
    float point3[3];
};
```

然后，具有两个相等点的 Triangle3D 实例可以被消费者线程视为终止信号。

我们唯一的限制是，终止必须由生产者处理，因为资源流是单向的。如果要使用消费者线程来实现此目的，则应应用前一节中描述的技术之一。

为了说明这一概念，在清单 3.15 所示的示例中，执行了一个函数的多线程集成。生产者线程将共享缓冲区中消费者线程在计算范围特定部分结果时应遵循的规范存入缓冲区，即范围边界和分区数量。该程序大致遵循第 2.4.4 节中描述的映射-规约（map-reduce）模式。

集成使用梯形法则进行：集成区域 [a, b] 被分割为 n 个等宽切片，长度为 h，如图 3.12 所示。面积为

