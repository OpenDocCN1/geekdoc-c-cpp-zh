
## 20.2 Stacks

栈的目的是反转一系列术语的顺序。栈是通过将每个可堆叠对象传递到紧随其前身之后（或位于其上方）的栈中来构建的。在此过程中，构建了一个链表，其中第一个对象位于第二个对象之下，第二个对象位于第三个对象之下，以此类推，直到到达顶部。对象通过先访问顶部对象，然后将下一个对象提升到顶部来从栈中检索。这种顺序称为 LIFO——后进先出（Last In, First Out）。栈使用四种方法：(1) push，将对象放在栈的顶部位置；(2) empty，测试栈是否为空或包含一个或多个对象；(3) top，访问当前位于栈顶的对象；(4) pop，从栈中移除当前顶部对象，并将栈中的下一个对象提升到顶部。

以下程序使用栈模板类来说明双精度值类。在此示例中，栈被定义为双精度元素的栈，并说明了上述四个函数的用法。第一个 while 循环将元素接纳到栈中，第二个 while 循环显示栈顶的每个元素，然后使用 pop 方法将其从顶部位置移除。栈对象的名称为 intStack，整数数值被压入栈中。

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

如程序运行的以下输出所示，该程序反转了输入到其中的整数的顺序。

```
Enter an integer: 1
Enter an integer: 2
Enter an integer: 3
Enter an integer: ^Z
^Z
Reversed list of inputs 3 2 1
```

可以看出，该程序允许用户将多个项目放入栈中，然后一次检索并显示它们，直到栈为空。第一个 while 语句是项目一次接一次进入栈的位置。请注意，此 while 标题包含一个逗号分隔的表达式列表。前两个表达式使用 cout << 语句提示用户，然后使用 cin >> 语句将输入接收到程序中。这两个语句与要测试的条件无关。它们被放置在这些位置是因为这样做方便，且不违反 C++ 的语法规则。实际要测试的条件是表达式 !cin.eof()&&cin.good()。此条件出现在逗号分隔的表达式列表的最后。因为它在最后，所以它提供了要测试的条件值。

此列表中的前两个语句不贡献条件值，因为它们可能产生的任何值都在它们终止逗号出现的地方被丢弃。请注意，下面的 Queue、List 和 Iterator 示例中使用了类似的复杂条件子句。

## 20.3 Queues

队列的目的是根据输入顺序维护一系列术语的顺序。队列是通过将队列中的每个对象传递到紧随其前身之后的队列中来构建的。在此过程中，构建了一个链表，其中第一个对象在第二个对象之前，第二个对象在第三个对象之前，以此类推。对象通过先访问前端对象，然后将下一个对象提升到前端来从队列中检索。这种顺序称为 FIFO——先进先出（First In, First Out）。队列使用四种方法：(1) push，将对象放入队列的末端位置；(2) empty，测试队列是否为空或包含一个或多个对象；(3) front，访问队列前端的当前对象；(4) pop，从队列前端移除当前前端对象，并将队列中的下一个对象提升到当前前端对象。

以下程序使用队列模板类来说明双精度值类。在此示例中，队列被定义为双精度元素的队列，并说明了上述四个函数的用法。第一个 while 循环将元素接纳到队列中，第二个 while 循环显示队列前端的每个元素，然后使用 pop 方法将其从前端位置移除，以将下一个元素提升到队列前端。队列对象的名称为 doubleQueue，双精度数值被输入到队列中。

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

该程序的以下输出表明，输入到队列中的数值保持其原始顺序。

```
Enter a number: 1.23
Enter a number: 2.34
Enter a number: 3.45
Enter a number: ^Z
^Z
Output Queue values are 1.23 2.34 3.45
```

## 20.4 Iterators

迭代器的目的是通过调用方法来指定列表的处理。（顺便说一句，此处介绍迭代器是因为它们与以下两个部分中出现的列表和向量示例一起使用。）最初，实例化一个对象来管理迭代，如下面通过对象 output 的定义所示。可以看出，output 被定义为类 std::ostream_iterator<double> 的一个对象。随后，调用 STL copy 方法来指定与 doubleList 对象关联的所有元素（从开头到结尾）将被传递给 output 对象。此后，它们将显示到用户的主输出设备。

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

该程序将输入元素压入列表的前端，从而反转了它们的顺序。然后，使用迭代器按该顺序显示列表。

```
Enter a number: 1
Enter a number: 2
Enter a number: 3
Enter a number: 4
Enter a number: ^Z
^Z
4 3 2 1
```

迭代器用于实现输入流和输出流。以下示例显示了名为 inputDouble 的 istream_iterator 对象的用法。该对象本身使用重载构造函数实例化，该构造函数指示 cin 对象作为用户数据的源。最初，inputDouble 对象提供指向第一个用户输入数据值的指针。该数据值在 while 循环中被访问和处理，随后，inputDouble 对象的指针递增以推进到输入流中的下一个数据值。在此程序中，当找到输入结束（即 cin.eof()）或遇到无效数据（即 !cin.good()）时，数据输入终止。

最后，程序实例化一个名为 outputDouble 的 ostream_iterator 对象，以使用 cout 对象向用户的输出显示提供输出。然后，要输出的字段被赋给 outputDouble 对象所指向的字段。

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

该程序的输出如下所示。使用 istream_iterator inputDouble 将三个带小数部分的十进制数输入到程序中，后跟 EOF 输入终止符。然后，输出行显示带引号的字面量，后跟
