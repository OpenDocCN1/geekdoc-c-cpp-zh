

## 12.1 栈

类 stack<> 实现一个栈（也称为 LIFO）。使用 push()，可以向栈中插入任意数量的元素（图 12.1）。使用 pop()，可以按插入的相反顺序移除元素（“后进先出”）。

![](img/8a9501e41ef5a1a81950dd243b7e272b_660_0.png)

图 12.1. 栈的接口

要使用栈，必须包含头文件 <stack>：

```
#include <stack>
```

在 <stack> 中，类 stack 的定义如下：

```
namespace std {
    template <typename T,
              typename Container = deque<T>>
    class stack;
}
```

第一个模板参数是元素的类型。可选的第二个模板参数定义栈内部用于其元素的容器。默认容器是 deque。之所以选择它，是因为与向量不同，deque 在移除元素时会释放其内存，并且在重新分配时不需要复制所有元素（有关何时使用哪种容器的讨论，请参见第 7.12 节，第 392 页）。

例如，以下声明定义了一个整数栈：

```
std::stack<int> st; // integer stack
```

栈的实现只是将操作映射到内部使用的容器的相应调用上（图 12.2）。你可以使用任何提供成员函数 back()、push_back() 和 pop_back() 的序列容器类。例如，你也可以使用 vector 或 list 作为元素的容器：

```
std::stack<int, std::vector<int>> st; // integer stack that uses a vector
```

![](img/8a9501e41ef5a1a81950dd243b7e272b_661_0.png)

图 12.2. 栈的内部接口

### 12.1.1 核心接口

栈的核心接口由成员函数 push()、top() 和 pop() 提供：

- push() 向栈中插入一个元素。
- top() 返回栈中的下一个元素。
- pop() 从栈中移除一个元素。

请注意，pop() 移除下一个元素但不返回它，而 top() 返回下一个元素但不移除它。因此，你必须始终同时调用这两个函数来处理并移除栈中的下一个元素。这个接口有些不方便，但如果你只想移除下一个元素而不处理它，它的性能更好。请注意，如果栈中没有元素，top() 和 pop() 的行为是未定义的。提供了成员函数 size() 和 empty() 来检查栈是否包含元素。

如果你不喜欢 stack<> 的标准接口，可以轻松编写一个更方便的接口。示例请参见第 12.1.3 节，第 663 页。

### 12.1.2 使用栈的示例

以下程序演示了类 stack<> 的用法：

```
// contadapt/stack1.cpp
#include <iostream>
#include <stack>
using namespace std;
int main()
{
    stack<int> st;

    // push three elements into the stack
    st.push(1);
    st.push(2);
    st.push(3);

    // pop and print two elements from the stack
    cout << st.top() << ' ';
    st.pop();
    cout << st.top() << ' ';
    st.pop();

    // modify top element
    st.top() = 77;

    // push two new elements
    st.push(4);
    st.push(5);

    // pop one element without processing it
    st.pop();

    // pop and print remaining elements
    while (!st.empty()) {
        cout << st.top() << ' ';
        st.pop();
    }
    cout << endl;
}
```

程序的输出如下：

```
3 2 4 77
```

请注意，当使用非平凡元素类型时，你可以考虑使用 std::move() 插入不再使用的元素，或使用 emplace() 让栈在内部创建元素（两者均自 C++11 起可用）。

```
stack<pair<string,string>> st;

auto p = make_pair("hello", "world");
st.push(move(p)); // OK, if p is not used any more

st.emplace("nico", "josuttis");
```

## 12.1.3 用户定义的栈类

标准类 stack<> 更看重速度而非便利性和安全性。这通常不是我所偏好的，因此我编写了自己的栈类，它具有以下两个优势：

- 1. pop() 返回下一个元素。
- 2. 当栈为空时，pop() 和 top() 会抛出异常。

此外，我省略了普通栈用户不需要的成员，例如比较操作。我的栈类定义如下：

```
// contadapt/Stack.hpp
/****************************************************************
 * Stack.hpp
 *
 * - safer and more convenient stack class
 ****************************************************************/
#ifndef STACK_HPP
#define STACK_HPP

#include <deque>
#include <exception>

template <typename T>
class Stack {
protected:
    std::deque<T> c;         // container for the elements

public:
    // exception class for pop() and top() with empty stack
    class ReadEmptyStack : public std::exception {
    public:
        virtual const char* what() const throw() {
            return "read empty stack";
        }
    };

    // number of elements
    typename std::deque<T>::size_type size() const {
        return c.size();
    }

    // is stack empty?
    bool empty() const {
        return c.empty();
    }

    // push element into the stack
    void push(const T& elem) {
        c.push_back(elem);
    }

    // pop element out of the stack and return its value
    T pop() {
        if (c.empty()) {
            throw ReadEmptyStack();
        }
        T elem(c.back());
        c.pop_back();
        return elem;
    }

    // return value of next element
    T& top() {
        if (c.empty()) {
            throw ReadEmptyStack();
        }
        return c.back();
    }
};

#endif /* STACK_HPP */
```

有了这个栈类，之前的栈示例可以写成如下形式：

```
// contadapt/stack2.cpp
#include <iostream>
#include <exception>
#include "Stack.hpp" // use special stack class
using namespace std;

int main()
{
    try {
        Stack<int> st;

        // push three elements into the stack
        st.push(1);
        st.push(2);
        st.push(3);

        // pop and print two elements from the stack
        cout << st.pop() << ' ';
        cout << st.pop() << ' ';

        // modify top element
        st.top() = 77;

        // push two new elements
        st.push(4);
        st.push(5);

        // pop one element without processing it
        st.pop();

        // pop and print three elements
        // ERROR: one element too many
        cout << st.pop() << ' ';
        cout << st.pop() << endl;
        cout << st.pop() << endl;
        cout << st.pop() << endl;
    }
    catch (const exception& e) {
        cerr << "EXCEPTION: " << e.what() << endl;
    }
}
```

额外的最后一次 pop() 调用会强制触发错误。与标准栈类不同，这个类会抛出异常，而不是导致未定义的行为。程序的输出如下：

```
3 2 4 77
EXCEPTION: read empty stack
```

## 12.1.4 类 stack<> 详解

stack<> 接口或多或少直接映射到内部使用的容器的相应成员。例如：

```
namespace std {
    template <typename T, typename Container = deque<T>>
    class stack {
    public:
        typedef typename Container::value_type      value_type;
        typedef typename Container::reference       reference;
        typedef typename Container::const_reference const_reference;
        typedef typename Container::size_type       size_type;
        typedef          Container                  container_type;

    protected:
        Container c; // container
    public:
        bool empty() const { return c.empty(); }
        size_type size() const { return c.size(); }
        void push(const value_type& x) { c.push_back(x); }
        void push(value_type&& x) { c.push_back(move(x)); }
        void pop() { c.pop_back(); }
        value_type& top() { return c.back(); }
        const value_type& top() const { return c.back(); }
        template<typename... Args>
        void emplace(Args&&... args) {
            c.emplace_back(std::forward<Args>(args)...); }
        void swap(stack& s) ... { swap(c,s.c); }
        ...
    };
}
```

有关提供的成员和操作的详细信息，请参见第 12.4 节，第 645 页。

## 12.2 队列

类 queue<> 实现一个队列（也称为 FIFO）。使用 push()，可以插入任意数量的元素（图 12.3）。使用 pop()，可以按插入的相同顺序移除元素（“先进先出”）。因此，队列充当经典的数据缓冲区。

![](img/8a9501e41ef5a1a81950dd243b7e272b_666_0.png)

图 12.3. 队列的接口

要使用队列，必须包含头文件 <queue>：

```
#include <queue>
```

