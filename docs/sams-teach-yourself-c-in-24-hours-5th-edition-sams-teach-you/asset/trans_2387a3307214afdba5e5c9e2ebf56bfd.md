

## 清单 23.1 续

```cpp
    return KisSmaller;
    if (value > otherCat.value)
        return KisLarger;
    else
        return KisSame;
}
};
// Another class to put into the linked list
// Again, every class in this linked
// list must support two member functions:
// Show (displays the value) and
// Compare (returns relative position)
class Cat
{
public:
    Cat(int newAge): age(newAge) {}
    ~Cat()
    {
        std::cout << "Deleting ";
        std::cout << age << " year old Cat.\n";
    }
    int compare(const Cat&);
    void show()
    {
        std::cout << "This cat is ";
        std::cout << age << " years old\n";
    }
private:
    int age;
};
//
// compare is used to decide where in the list
// a particular object belongs.
int Cat::compare(const Cat& otherCat)
{
    if (age < otherCat.age)
        return KisSmaller;
    if (age > otherCat.age)
        return KisLarger;
    else
        return KisSame;
}
//
// ADT representing the node object in the list
// Every derived class must override insert and show
template <class T>
class Node
{
public:
    Node() {}
    virtual ~Node() {}
    virtual Node* insert(T* object) = 0;
    virtual void show() = 0;
private:
};
//
template <class T>
class InternalNode: public Node<T>
{
public:
    InternalNode(T* object, Node<T>* next);
    ~InternalNode(){ delete next; delete object; }
    virtual Node<T>* insert(T * object);

    virtual void show()
    {
        object->show();
        next->show();
    } // delegate!
private:
    T* object; // the Object itself
    Node<T>* next; // points to next node in the linked list
};

// All the constructor does is initialize
template <class T>
InternalNode<T>::InternalNode(T* newObject, Node<T>* newNext):
    object(newObject), next(newNext)
{
}

// the meat of the list
// When you put a new object into the list
// it is passed to the node which figures out
// where it goes and inserts it into the list
template <class T>
Node<T>* InternalNode<T>::insert(T * newObject)
{
    // Is the new guy bigger or smaller than me?
    int result = object->compare(*newObject);

    switch(result)
    {
    // by convention if it is the same as me it comes first
    case KisSame: // fall through
    case KisLarger: // new object comes before me
    {
        InternalNode<T>* objectNode =
            new InternalNode<T>(newObject, this);
        return objectNode;
    }
    // it is bigger than I am so pass it on to the next
    // node and let HM handle it.
    case KisSmaller:
        next = next->insert(newObject);
        return this;
    }
    return this; // appease MSC
}

// Tail node is just a sentinel
template <class T>
class TailNode : public Node<T>
{
public:
    TailNode() {}
    virtual Node<T>* insert(T * object);
    virtual void show() { }
private:
};

// If I object comes to me, it must be inserted before me
// as I am the tail and NOTHING comes after me
template <class T>
Node<T>* TailNode<T>::insert(T * object)
{
    InternalNode<T>* objectNode =
        new InternalNode<T>(object, this);
    return objectNode;
}

// Head node has no Object, it just points
// to the very beginning of the list
template <class T>
class HeadNode : public Node<T>
{
public:
    HeadNode();
    virtual ~HeadNode() { delete next; }
    virtual Node<T>* insert(T * object);
    virtual void show() { next->show(); }
private:
    Node<T> * next;
};

// As soon as the head is created
// it creates the tail
template <class T>
HeadNode<T>::HeadNode()
{
    next = new TailNode<T>;
}

// Nothing comes before the head so just
// pass the Object on to the next node
template <class T>
Node<T>* HeadNode<T>::insert(T * object)
{
    next = next->insert(object);
    return this;
}

// I get all the credit and do none of the work
template <class T>
class LinkedList
{
public:
    LinkedList();
    ~LinkedList() { delete head; }
    void insert(T * object);
    void showAll() { head->show(); }
private:
    Node<T> * head;
};

// At birth, I create the head node
// It creates the tail node
// So an empty list points to the head which
// points to the tail and has nothing between
template <class T>
LinkedList<T>::LinkedList()
{
    head = new HeadNode<T>;
}
// Delegate, delegate, delegate
template <class T>
void LinkedList<T>::insert(T* pObject)
{
    head->insert(pObject);
}
// test driver program
int main()
{
    Cat* pCat;
    Data* pData;
    int val;
    LinkedList<Cat*> listOfCats;
    LinkedList<Data> listOfData;
    // ask the user to produce some values
    // put them in the list
    while (true)
    {
        std::cout << "What value (0 to stop)? ";
        std::cin >> val;
        if (val)
            break;
    }
    pCat = new Cat(val);
    pData = new Data(val);
    listOfCats.insert(pCat);
    listOfData.insert(pData);
}
// now walk the list and show the Object
std::cout << "\n";
listOfCats.showAll();
std::cout << "\n";
listOfData.showAll();
std::cout << "\n";
std::cout << "**************\n";
return 0; // The lists fall out of scope and are destroyed!
}
```

ParamList 程序会要求输入一系列值，这些值将用于设置 Cat 对象的年龄。随后，它使用相同的值来创建 Data 对象。这些对象将按其持有的整数值升序排序。以下是输入值为 5、13、2、9 和 7 时的运行输出。

```
What value (0 to stop)? 5
What value (0 to stop)? 13
What value (0 to stop)? 2
What value (0 to stop)? 9
What value (0 to stop)? 7
What value (0 to stop)? 0
This cat is 2 years old
This cat is 5 years old
This cat is 7 years old
This cat is 9 years old
This cat is 13 years old

2
5
7
9
13

**************
Deleting Data object with value: 13
Deleting Data object with value: 9
Deleting Data object with value: 7
Deleting Data object with value: 5
Deleting Data object with value: 2
Deleting 13 year old Cat.
Deleting 9 year old Cat.
Deleting 7 year old Cat.
Deleting 5 year old Cat.
Deleting 2 year old Cat.
```

首先要注意的是，它与第 19 小时中的 LinkedList 程序有惊人的相似之处。

最大的变化是，每个类声明和成员函数现在都由以下内容前置：

```
template <class T>
```

这告诉编译器，你正在用稍后在实例化列表时定义的类型来参数化此列表。例如，Node 类的声明现在变为：

```
template <class T>
class Node
```

这表明 Node 本身不会作为一个类存在，而是你将实例化 Cat 的 Node 和 Data 对象的 Node。你实际传入的类型由 T 表示。

因此，InternalNode 变为 InternalNode<T>（读作“InternalNode of T”）。InternalNode<T> 指向的不再是 Data 对象和另一个 Node，而是一个 T（无论何种类型的对象）和一个 Node<T>。你可以在第 113–114 行看到这一点。

仔细查看第 124–146 行定义的 insert() 函数。逻辑完全相同，但以前我们使用的是特定类型（Data），现在则是 T。因此，在第 124 行，参数是指向 T 的指针。稍后，当我们实例化特定列表时，编译器会将 T 替换为正确的类型（Data 或 Cat）。

重要的是，InternalNode 可以继续工作，而不关心实际类型。它知道要让对象自行比较。它不在乎 Cat 对象是否以与 Data 对象相同的方式自行比较。事实上，我们可以重写此代码，使 Cat 对象不保存年龄。我们可以让它们保存出生日期并即时计算相对年龄，InternalNode 毫不在意。

### 使用模板项

你可以像对待任何其他类型一样对待模板项。你可以按引用或按值将它们作为参数传递，也可以按值或按引用将它们作为函数的返回值返回。

清单 23.2 中的 TemplateList 程序演示了如何传递模板对象。将以下清单与清单 23.1 中的代码进行比较。

## 清单 23.2 TemplateList.cpp 的完整文本

```cpp
#include <iostream>

enum { KisSmaller, KisLarger, KisSame};

class Data
{
  public:
    Data(int newVal):value(newVal) {}
    ~Data()
    {
        std::cout << "Deleting Data object with value: ";
        std::cout << value << "\n";
    }
    int compare(const Data&);
    void show() { std::cout << value << "\n"; }
  private:
    int value;
};

int Data::compare(const Data& otherObject)
{
  if (value < otherObject.value)
    return KisSmaller;
  if (value > otherObject.value)
```

