

```cpp
int main() {
    MyClass^ ageGuess = gcnew MyClass(); // g.c. - new
    Adult^ parent = gcnew Adult();
    Senior^ grandfather = gcnew Senior();
    if (ageGuess->isSenior<Adult^>(parent))
        Console::WriteLine("\"parent\" is a senior");
    else
        Console::WriteLine("\"parent\" is not a senior");
    if (ageGuess->isSenior<Senior^>(grandfather))
        Console::WriteLine("\"grandfather\" is a senior");
    else
        Console::WriteLine("\"grandfather\" is not a senior");
}
```

使用泛型类的语法与使用普通类的语法不同。当将泛型类用作类型来定义变量时，需要在类名后追加符号 ^，例如 MyClass^、Adult^ 和 Senior^。访问对象的成员时，将使用箭头符号 ->，例如 ageGuess->isSenior。创建对象时将使用 gcnew，而 new 用于创建类实例，例如 Adult^ parent = gcnew Adult()。

### 3.9.3 案例研究：在 C++ 中实现多线程

在了解泛型类后，我们可以开始在 C++ 中实现多线程程序。我们将使用一个简单的问题作为案例研究，以便专注于多线程程序的创建。我们要解决的问题是对一个大型数字数组求和。假设数组的大小为 1,000,000。如果不应用多线程，我们将使用一个循环一百万次来对数字求和。现在，假设我们有 p 个处理器，可以将数组分成 p 个数组，并让一个处理器加 1/p 的数字。在所有处理器完成加法后，我们将 p 个和相加以获得最终和。图 3.13 说明了该过程，该过程包含三个步骤：

- **映射**: 将输入域分成 p 个部分，在本示例中 p = 4，并并行对所有部分求和。多线程编程可以帮助并行完成任务。
- **自旋同步**: 等待所有部分的计算（加法）完成。
- **归约**: 合并（加法）所有部分的结果以获得最终结果。

此过程称为 MapReduce。该名称来自第 4 章将讨论的高阶函数 Map 和 Reduce。MapReduce 已在许多领域广泛使用。例如，Web 搜索引擎以这种方式使用 MapReduce：要搜索的域被划分为子域。搜索引擎实例并行搜索这些域。所有搜索引擎实例的简短结果列表被合并（归约）为单个结果列表。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_240_0.png)

图 3.13. 使用 MapReduce 对一百万个数字求和。

下面的 C++ 程序包含两个对一百万个数字求和的实现。一个实现使用单线程，第二个实现基于 MapReduce 过程使用多线程。两个实现的执行时间将在最后进行比较。

```cpp
#include "stdafx.h"
#include <iostream>
#include <random>
#include <math.h>
#include <time.h>
#include <System.dll>
using namespace System;
using namespace System::Threading;
using namespace std;
// Create a global variable to store the values
#define ARRAY_SIZE 1000000
double ARRAY[ARRAY_SIZE]; // create a global array
// The ThreadClass class contains the function to be started as a thread.
public ref class ThreadClass // It is a generic class to be instantiated.
private:
// State information used in the task.
char* threadName;
int s_index; // start
int e_index; // end
public:
ThreadClass() { } // Default constructor
// The constructor obtains the state information
ThreadClass(char* name, int start_index, int end_index) {
threadName = name; // Parameter passing by name
s_index = start_index;
	e_index = end_index;
}
// The thread function adds numbers in the given range.
void SumFunc() {
	double sum = 0;
	for (int i = s_index; i < e_index; i++) {
		sum = sum + ARRAY[i] / ARRAY_SIZE; // make small
	}
	printf("%s: - sum = %f\n", threadName, sum*ARRAY_SIZE);
	switch (threadName[7]) { // extract the thread number
		// store sub sums into the array elements 1, 2, 3, and 4
		case '1': ARRAY[1] = sum; break;
		case '2': ARRAY[2] = sum; break;
		case '3': ARRAY[3] = sum; break;
		case '4': ARRAY[4] = sum; break;
	}
}
// Entry point for MultiThreading, in which threads are created and started
public ref class MainClass {
public:
	static void Main() {
		clock_t START_TIME, END_TIME;
		// Generate random numbers and store them into a global array
		for(int index = 0; index < ARRAY_SIZE; index++) {
			ARRAY[index] = rand();
		}
		// without multithreading
		START_TIME = clock();
		double sum = 0;
		for (int i = 0; i < ARRAY_SIZE; i++) {
			sum = sum + ARRAY[i]/ARRAY_SIZE;
		}
		printf("Final Sum without threading = %f\n", sum*ARRAY_SIZE);
		END_TIME = clock();
		printf("Final Sum without threading completed in %0.4f seconds.\n",
		(END_TIME - START_TIME) / (float)CLOCKS_PER_SEC);
		// create four thread objects
		ThreadClass^ OBJECT1 = gcnew ThreadClass("THREAD 1", 0,
			(ARRAY_SIZE/4) * 1);
		ThreadClass^ OBJECT2 = gcnew ThreadClass("THREAD 2", (ARRAY_SIZE/4),
			(ARRAY_SIZE/4) * 2);
		ThreadClass^ OBJECT3 = gcnew ThreadClass("THREAD 3", (ARRAY_SIZE/4) * 2,
			(ARRAY_SIZE/4) * 3);
		ThreadClass^ OBJECT4 = gcnew ThreadClass("THREAD 4", (ARRAY_SIZE/4) * 3,
			(ARRAY_SIZE/4) * 4);
		// Create four threads from the thread objects using library class Thread
		Thread^ THREAD1 = gcnew Thread(gcnew ThreadStart(OBJECT1,
			&ThreadClass::SumFunc));
		Thread^ THREAD2 = gcnew Thread(gcnew ThreadStart(OBJECT2,
			&ThreadClass::SumFunc));
		Thread^ THREAD3 = gcnew Thread(gcnew ThreadStart(OBJECT3,
			&ThreadClass::SumFunc));
		Thread^ THREAD4 = gcnew Thread(gcnew ThreadStart(OBJECT4,
			&ThreadClass::SumFunc));
		START_TIME = clock();
		// Start running the four threads
		THREAD1->Start();
		THREAD2->Start();
		THREAD3->Start();
		THREAD4->Start();
		// Spin Synchronization: Wait for all threads to complete
		// before adding the sub-sums to obtain the final sum
		THREAD1->Join(); // wait until the thread terminates
		THREAD2->Join();
		THREAD3->Join();
		THREAD4->Join();
		sum = ARRAY[1]+ARRAY[2]+ARRAY[3]+ARRAY[4];
		printf("Final sum = %f\n", sum*ARRAY_SIZE);
		END_TIME = clock();
		printf("Entire threads process completed in %0.4f seconds.\n",
		(END_TIME - START_TIME) / (float)CLOCKS_PER_SEC);
	};
	int main() // The main() of C++ must be a global function {
		MainClass::Main(); // call the MainClass's Main() function
	}
}
```

程序的输出如图 3.14 所示。它显示了不使用多线程的简单 for 循环实现的执行时间（0.046 秒）、每个线程的时间（以时钟周期为单位），以及整个多线程实现使用的时间（0.172 秒）。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_243_0.png)

图 3.14. 程序输出，显示执行时间。

为什么多线程解决方案比单线程实现更慢？原因是计算太简单。创建线程和同步线程的开销超过了并行计算的好处。只有当计算任务较重时（例如求解方程组和搜索 Web），多线程才有意义。

## 3.10 总结

在本章中，我们首先简要回顾了面向对象范式的原则。然后讨论了类的组成和定义，包括通过定义类的 public、protected 和 private 成员来实现信息隐藏。使用一个大型程序示例来解释相关概念。理解编程语言中的内存管理是理解全局/静态、栈和堆变量的内存分配和释放的关键。在讨论内存管理之后，我们更有利于理解类的构造函数和析构函数。C++ 中的垃圾回收由栈管理、析构函数和显式 `delete` 操作共同完成。在第 3.4 节中，我们研究了面向对象编程范式的主要特性——包括类继承、基于继承的类层次结构、多态指针、虚函数和晚期绑定——这些特性支持多态函数调用。同样，我们使用了一个大型示例，即 `Personnel` 层次结构，来说明本节所学习的概念和原则。第 3.5 节介绍了 C++ 中的重载特性，包括函数重载和运算符重载。第 3.6 节讨论了 C++ 标准输入和输出以及文件操作。第 3.7 节介绍了计算机系统中的异常以及如何在 C++ 中编写异常处理程序。最后，第 3.8 节将本章学习的所有概念应用于一个案例研究。最后，第 3.9 节简要研究了 C++ 中的泛型类、泛型函数和泛型类型以及并行计算和 C++ 中的多线程。

