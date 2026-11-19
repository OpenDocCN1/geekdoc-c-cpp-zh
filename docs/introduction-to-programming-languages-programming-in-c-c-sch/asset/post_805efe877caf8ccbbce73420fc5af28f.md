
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

The syntax for using a generic class is different from that for using a normal class. When using a generic class as a type to define a variable, we need to append the symbol ^ to the class name, for example, MyClass^, Adult^, and Senior^. For accessing the member of an object, arrow notation -> will be used, for example, ageGuess->isSenior. For creating an object, gcnew will be used, while new is used to create a class instance, for example, Adult^ parent = gcnew Adult().

### 3.9.3 Case Study: Implementing multithreading in C++

After being introduced to the generic class, we can start to implement a multithreading program in C++. We will use a simple problem as our case study, so that we can focus on the creation of a multithreading program. The problem we will solve is to add a large array of numbers. Assume the size of the array is 1,000,000. Without applying multithreading, we would use a for-loop that iterates a million time to add the numbers. Now, we assume that we have p processors, and we can split the array into p arrays, and let one processor add 1/p of the numbers. After all of the processors have completed the addition, we add the p sums to obtain the final sum. Figure 3.13 illustrates the process, which consists of three steps:

- **Map**: Divide the input domain into p parts, where p = 4 in this example, and add all the parts in parallel. Multithreading programming can help in completing the tasks in parallel.
- **Spin synchronization**: Wait for the computation (addition) of all the parts to complete.
- **Reduce**: Combine (add) the results from all the parts to obtain the final result.

This process is called MapReduce. The name comes from the higher-order functions Map and Reduce to be discussed in Chapter 4. MapReduce has been widely used in many areas. For example, the web search engines use MapReduce in this way: The domains to be searched are divided into subdomains. The search engine instances search the domains in parallel. The short lists of results from all search engine instances are merged (reduced) into a single list of results.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_240_0.png)

Figure 3.13. Adding a million numbers using MapReduce.

The C++ program below includes two implementations that add a million numbers. One implementation uses a single thread and the second implementation uses multithreading based on the MapReduce process. The execution times of the two implementations are compared at the end.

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

The output of the program is given in Figure 3.14. It shows the execution time (0.046 second) of a simple for-loop implementation without using multithreading, the time of each thread (in clock cycles), and the time (0.172 second) used by the entire threading implementation.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_243_0.png)

Figure 3.14. Output of the program, showing the execution time.

Why is the multithreading solution slower than the single threading implementation? The reason is that the calculation is too simple. The overhead of creating threads and synchronizing the threads exceeds the benefit of parallel computing. Multithreading will make sense only if the computing tasks are heavy, such as solving equation systems and searching the web.

## 3.10 Summary

In this chapter, we first briefly reviewed the principles of the object-oriented paradigm. We then discussed class composition and definition, including information hiding through defining public, protected, and private members of a class. A large program example was used to explain the related concepts. Understanding memory management in a programming language is the key to understanding memory allocation and deallocation of global/static, stack, and heap variables. After the discussion of the memory management, we are in a much better position to understand the constructor and destructor of a class. Garbage collection in C++ is done jointly by stack management, destructor and explicit `delete` operations. In Section 3.4, we studied the major features of the object-oriented programming paradigm—including class inheritance, inheritance-based class hierarchy, polymorphic pointer, virtual functions, and late binding—that support polymorphic function calls. Again, we used a large example, the `Personnel` hierarchy, to illustrate the concepts and principles we studied in this section. Section 3.5 presented the overloaded features in C++, including function overloading and operator overloading. Section 3.6 discussed C++ standard input and output, as well as the file operations. Section 3.7 introduced the exceptions in computer systems and how to write exception handlers in C++. Finally, Section 3.8 put all the concepts learned in this chapter in a case study. Finally, Section 3.9 briefly studied generic class, generic functions, and generic types in C++ and parallel computing and multithreading in C++.
