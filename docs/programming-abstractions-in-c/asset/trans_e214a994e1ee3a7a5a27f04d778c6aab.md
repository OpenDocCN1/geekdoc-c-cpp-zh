

## 图 5-5 模拟结账队列的程序

```cpp
/*
 * File: CheckoutLine.cpp
 *
 * This program simulates a checkout line, such as one you
 * might encounter in a grocery store. Customers arrive at
 * the checkout stand and get in line. Those customers wait
 * in the line until the cashier is free, at which point
 * they are served and occupy the cashier for some period
 * of time. After the service time is complete, the cashier
 * is free to serve the next customer in the line.
 *
 * In each unit of time, up to the constant SIMULATION_TIME,
 * the following operations are performed:
 *
 * 1. Determine whether a new customer has arrived.
 *    New customers arrive randomly, with a probability
 *    determined by the constant ARRIVAL_PROBABILITY.
 *
 * 2. If the cashier is busy, note that the cashier has
 *    spent another minute with that customer. Eventually,
 *    the customer's time request is satisfied, which frees
 *    the cashier.
 *
 * 3. If the cashier is free, serve the next customer in line.
 *    The service time is taken to be a random period between
 *    MIN_SERVICE_TIME and MAX_SERVICE_TIME.
 *
 * At the end of the simulation, the program displays the
 * simulation constants and the following computed results:
 *
 * o The number of customers served
 * o The average time spent in line
 * o The average number of people in line
 */
#include <iostream>
#include <iomanip>
#include "queue.h"
#include "random.h"
using namespace std;

/* Constants */

const double ARRIVAL_PROBABILITY = 0.05;
const int MIN_SERVICE_TIME = 5;
const int MAX_SERVICE_TIME = 15;
const int SIMULATION_TIME = 2000;

/* Function prototypes */

void runSimulation(int & nServed, int & totalWait, int & totalLength);
void printReport(int nServed, int totalWait, int totalLength);

/* Main program */
int main() {
    int nServed;
    int totalWait;
    int totalLength;
    runSimulation(nServed, totalWait, totalLength);
    printReport(nServed, totalWait, totalLength);
    return 0;
}

/* Function: runSimulation
 * Usage: runSimulation();
 * ----------------------
 * This function runs the actual simulation. The number of
 * customers served, the sum of the customer waiting times,
 * the sum of the queue length in each time step are
 * returned through the reference parameters.
 */
void runSimulation(int & nServed, int & totalWait, int & totalLength) {
    Queue<int> queue;
    int timeRemaining = 0;
    nServed = 0;
    totalWait = 0;
    totalLength = 0;
    for (int t = 0; t < SIMULATION_TIME; t++) {
        if (randomChance(ARRIVAL_PROBABILITY)) {
            queue.enqueue(t);
        }
        if (timeRemaining > 0) {
            timeRemaining--;
        } else if (!queue.isEmpty()) {
            totalWait += t - queue.dequeue();
            nServed++;
            timeRemaining = randomInteger(MIN_SERVICE_TIME, MAX_SERVICE_TIME);
        }
        totalLength += queue.size();
    }
}

/* Function: printReport
 * Usage: printReport(nServed, totalWait, totalLength);
 * This function reports the results of the simulation.
 */
void printReport(int nServed, int totalWait, int totalLength) {
   cout << "Simulation results given the following constants."
        << endl;
   cout << fixed << setprecision(2);
   cout << "SIMULATION_TIME: " << setw(4)
        << SIMULATION_TIME << endl;
   cout << "ARRIVAL_PROBABILITY: " << setw(7)
        << ARRIVAL_PROBABILITY << endl;
   cout << "MIN_SERVICE_TIME: " << setw(4)
        << MIN_SERVICE_TIME << endl;
   cout << "MAX_SERVICE_TIME: " << setw(4)
        << MAX_SERVICE_TIME << endl;
   cout << endl;
   cout << "Customers served: " << setw(4) << nServed << endl;
   cout << "Average waiting time: " << setw(7)
        << double(totalWait) / nServed << endl;
   cout << "Average queue length: " << setw(7)
        << double(totalLength) / SIMULATION_TIME << endl;
}
```

排队线本身自然地被表示为一个队列。队列中存储的值是该客户进入队列的时间，这样就可以确定该客户在到达队首之前在队列中等待了多少秒。

模拟由以下常量控制：

- SIMULATION_TIME—该常量指定模拟的持续时间。
- ARRIVAL_PROBABILITY—该常量指示新客户在单位时间内到达结账队列的概率。遵循标准统计惯例，概率表示为 0 到 1 之间的实数。
- MIN_SERVICE_TIME, MAX_SERVICE_TIME—这些常量定义客户服务时间的合法范围。对于任何特定客户，在收银台花费的时间是通过在此范围内选取一个随机整数来确定的。

模拟完成后，程序将报告模拟常量及以下结果：

- 服务的客户数量
- 客户在等待队列中花费的平均时间
- 等待队列的平均长度

例如，以下示例运行显示了指定常量值下的模拟结果：

![](img/0b1a45d6f24e03accf8c3b950de16661_236_0.png)

模拟的行为在很大程度上取决于用于控制它的常量的值。例如，假设客户到达的概率从 0.05 增加到 0.10。使用这些参数运行模拟会给出以下结果：

![](img/0b1a45d6f24e03accf8c3b950de16661_236_1.png)

如你所见，将到达概率加倍会导致平均等待时间从不到九秒增长到超过一分钟，这显然是一个巨大的增加。性能不佳的原因是，模拟第二次运行中的到达率意味着新客户到达的速率与他们被服务的速率相同。当达到该到达水平时，队列长度和平均等待时间都会开始非常快速地增长。此类模拟使得可以尝试不同的参数值。那些实验反过来使得可以识别相应现实世界系统中的潜在问题来源。

## 5.4 Map 类

本节介绍另一种名为 *映射* 的泛型集合，它在概念上类似于字典。字典允许你查找一个单词以找到其含义。*映射* 是这一思想的推广，它在一个称为 **键** 的标识标签和一个关联的 **值** 之间提供关联，后者可能是一个更大、更复杂的结构。在字典示例中，**键** 是你要查找的单词，**值** 是其定义。

*映射* 在编程中有许多应用。例如，编程语言的解释器需要能够为变量赋值，然后可以通过名称引用这些变量。*映射* 使得维护变量名及其对应值之间的关联变得容易。在此上下文中使用时，*映射* 通常被称为 *符号表*，这只是同一概念的另一个名称。

除了本节描述的 `Map` 类之外，Stanford 库还提供一个结构和行为几乎相同的 `HashMap` 类。`HashMap` 类效率更高，但在某些应用中使用起来稍微不那么方便。目前，最好专注于 `Map` 类，直到你理解 *映射* 的一般工作原理。你将有机会在第 15 章了解这两种 *映射* 概念实现之间的区别。

### Map 类的结构

与本章前面介绍的集合类一样，`Map` 实现为一个模板类，必须同时用键类型和值类型进行参数化。例如，如果你想模拟一个将单个单词与其定义关联的字典，可以先按如下方式声明一个 `dictionary` 变量：

```
Map<string, string> dictionary;
```

同样，如果你正在实现一种编程语言，可以使用 `Map` 通过关联变量名和值来存储浮点变量的值，如下所示：

```
Map<string, double> symbolTable;
```

这些定义创建不包含任何键和值的空 *映射*。在两种情况下，你随后都需要向 *映射* 中添加键/值对。对于字典，你可以从数据文件中读取内容。对于符号表，每当出现赋值语句时，你就会添加新的关联。

