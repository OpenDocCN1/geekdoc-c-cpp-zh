
## 20.2 Stacks

The purpose of a stack is to reverse the order of a series of terms. A stack is constructed by passing each stackable object into the stack that is following, or on top of, its predecessor. In the process, a linked list is built in which the first object is beneath the second object, and the second is beneath the third, and so forth until you reach the top. Objects are retrieved from the stack by accessing the top object first, and then by promoting the next object to the top. This ordering is known as LIFO—Last In, First Out. There are four methods which are used by stacks: (1) push, which puts an object on the top position of the stack, (2) empty, which tests if the stack is empty or contains one or more objects, (3) top, which accesses the current object that is on the top of the stack, and (4) pop, which removes the current top object from the stack and promotes the next object in the stack to the top.

The following program uses the stack template class to illustrate a class of double-precision values. In this example, the stack is defined as a stack of double elements, and the usages of the four functions named above are illustrated. The first while loop admits elements into the stack, and the second while loop displays each element at the top of the stack and then removes it from the top position by using the pop method. The name of the stack object is intStack, and integer numerics are pushed onto the stack.

```
#include <iostream>
using namespace std;
#include <stack>

int main () {
std::stack<int> intStack;
int num;
while ( cout << "Enter an integer: ", cin >> num,
!cin.eof() && cin.good())
intStack.push(num);
cout << "Reversed list of inputs: ";
while (!intStack.empty())
{
    cout << intStack.top() << " ";
    intStack.pop(); }
cout << endl;
return 0;
}
```

As the following output from the program run shows, this program reverses the order of the integers that are entered into it.

```
Enter an integer: 1
Enter an integer: 2
Enter an integer: 3
Enter an integer: ^Z
^Z
Reversed list of inputs 3 2 1
```

As you can see, this program allows the user to put a number of items on the stack, and then it retrieves and displays them one at a time until the stack is empty. The first while statement is the place where the items are entered onto the stack one at a time. Note that this while header contains a comma-separated list of expressions. The first two expressions prompt the user with a cout << statement and then use a cin >> statement to receive input into the program. These two statements have nothing to do with the condition to be tested. They are placed in these positions because it is convenient to do so and it is not against the syntax rules of C++. The actual condition to be tested is the expression !cin.eof()&&cin.good(). This condition appears last in the list of comma-separated expressions. Because it is last, it provides the conditional value to be tested.

The first two statements in this list do not contribute to the conditional value because any values that they may have produced are discarded at the points where their terminating commas occur. Note that a similar complex conditional clause is used in the Queue, List, and Iterator examples below.

## 20.3 Queues

The purpose of a queue is to maintain the order of a series of terms according to the order in which they are entered. A queue is constructed by passing each object of the queue into the queue following its predecessor. In the process, a linked list is built in which the first object precedes the second object, the second precedes the third, and so forth. Objects are retrieved from the queue by accessing the front object first, and then by promoting the next object to the front. This ordering is known as FIFO—First In, First Out. There are four methods that are used by queues: (1) push, which puts an object into the terminal position of the queue, (2) empty, which tests if the queue is empty or contains one or more objects, (3) front, which accesses the current object at the front of the queue, and (4) pop, which removes the current front object from the front of the queue and to promote the next object in the queue to the current front object.

The following program uses the queue template class to illustrate a class of double-precision values. In this example, the queue is defined as a stack of double elements, and the usages of the four functions named above are illustrated. The first while loop admits elements into the queue, and the second while loop displays each element at the front of the queue and then removes it from the front position by using the pop method to promote the next element to the front of the queue. The name of the queue object is doubleQueue, and double-precision numerics are entered into the queue.

```
#include <iostream>
using namespace std;
#include <queue>

int main() {
    std::queue<double> doubleQueue;
    double num;
    while ( cout << "Enter a number: ", cin >> num,
            !cin.eof() && cin.good() )
        doubleQueue.push( num);

    cout << "Output Queue values are ";
    while (!doubleQueue.empty() ) {
        cout << doubleQueue.front() << " ";
        doubleQueue.pop();
    }

    cout << endl;
    return 0;
}
```

The following output of this program demonstrates that the numeric values that are entered into the queue are retained in their original order.

```
Enter a number: 1.23
Enter a number: 2.34
Enter a number: 3.45
Enter a number: ^Z
^Z
Output Queue values are 1.23 2.34 3.45
```

## 20.4 Iterators

The purpose of an iterator is to specify the processing of a list by invoking a method. (By the way, iterators are introduced here because they are used with the examples of lists and vectors that appear in the following two sections.) Initially, an object is instantiated to manage the iteration, which is demonstrated below by the definition of the object output. As we can see, output is defined as an object of the class std::ostream_iterator<double>. Subsequently, the STL copy method is invoked to specify that all elements that are associated with the doubleList object, from the beginning to the end, are to be passed to the output object. Thereafter, they are displayed to the user's primary output device.

```
#include <iostream>
using namespace std;
#include <list>

int main() {
    std::list<double> doubleList;
    double num;
    while ( cout << "Enter a number: ", cin >> num,
              !cin.eof() && cin.good () )
        doubleList.push_front (num);

    if ( !doubleList.empty () )
    {
        std::ostream_iterator <double> output ( cout, "" );
        std::copy ( doubleList.begin(), doubleList.end(), output );
    }

    cout << endl;
    return 0;
}
```

This program pushes the input elements onto the front of the list, which reverses their order. Then, the iterator is used to display the list in that order.

```
Enter a number: 1
Enter a number: 2
Enter a number: 3
Enter a number: 4
Enter a number: ^Z
^Z
4 3 2 1
```

Iterators are used to implement input streams as well as output streams. The example below shows the usage of an istream_iterator object named inputDouble. The object itself is instantiated using the overload constructor that indicates the cin object as the source of the user's data. Initially, the inputDouble object provides a pointer to the first user input data value. That data value is accessed and processed in the while loop, and subsequently, the pointer of the inputDouble object is incremented to advance to the next data value in the input stream. The data input is terminated in this program when either the end of input, i.e., cin.eof(), is found or invalid data is encountered, i.e., !cin.good().

Finally, the program instantiates an ostream_iterator object named outputDouble to provide output to the user's output display using the cout object. The field to be output is then assigned to the field pointed to by the outputDouble object.

```
#include <iostream>
using namespace std;
#include <iterator>

int main ( ) {
  double sum1 = 0, num;
  cout << "Enter a series of double-precision numbers." << endl;
  std::istream_iterator<double> inputDouble (cin);
  while ( !cin.eof( ) && cin.good( ) ) {
    num = *inputDouble;
    sum1+=num;
    ++inputDouble;
  }

  cout << "The sum is: ";
  std::ostream_iterator<double> outputDouble (cout);
  *outputDouble = sum1;
  cout << endl;
  return 0;
}
```

The output of this program is shown below. Three decimal numbers with fractional parts are entered into the program using istream_iterator inputDouble, followed by the EOF input terminator. Then, the line of output shows the display of the quoted literal, followed
