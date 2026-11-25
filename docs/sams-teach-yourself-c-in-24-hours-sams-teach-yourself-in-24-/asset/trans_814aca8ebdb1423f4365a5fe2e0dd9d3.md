

### 清单 19.1 续

```
17: // ( returns relative position)
18: class Data
19: {
20: public:
21: Data(int newVal):value(newVal) {}
22: Data() {}
23: int compare(const Data&);
24: void show() { std::cout << value << "\n"; }
25: private:
26: int value;
27: };
28:
29: // Compare is used to decide where in the list
30: // a particular object belongs.
31: int Data::compare(const Data& otherData)
32: {
33: if (value < otherData.value)
34: return kIsSmaller;
35: if (value > otherData.value)
36: return kIsLarger;
37: else
38: return kIsSame;
39: }
40:
41: // forward declarations
42: class Node;
43: class HeadNode;
44: class TailNode;
45: class InternalNode;
46:
47: // ADT representing the node object in the list.
48: // Every derived class must override insert and show.
49: class Node
50: {
51: public:
52: Node() {}
53: virtual ~Node() {}
54: virtual Node* insert(Data* data) = 0;
55: virtual void show() = 0;
56: private:
57: };
// This is the node that holds the actual object.
// In this case the object is of type Data.
// We'll see how to make this more general when
// we cover templates.
class InternalNode : public Node
{
public:
InternalNode(Data* data, Node* next);
virtual ~InternalNode() { delete next; delete data; }
virtual Node* insert(Data* data);
virtual void show()
{
data->show(); next->show(); // delegate!
}
private:
Data* data; // the data itself
Node* next; // points to next node in the linked list
};
// All the constructor does is to initialize
InternalNode::InternalNode(Data* newData, Node* newNext):
data(newData), next(newNext)
{
}
//
// The meat of the list.
// When you put a new object into the list
// it is passed to the node which figures out
// where it goes and inserts it into the list
Node* InternalNode::insert(Data* otherData)
{
// is the new guy bigger or smaller than me?
int result = data->compare(*otherData);

switch(result)
{
// by convention if it is the same as me it comes first
case kIsSame: // fall through
case kIsLarger: // new data comes before me
{
InternalNode* dataNode =
new InternalNode(otherData, this);
return dataNode;
}
//
// it is bigger than I am so pass it on to the next
// node and let IT handle it.
case kIsSmaller:
next = next->insert(otherData);
return this;
}
return this; // appease the compiler
}
// Tail node is just a sentinel
class TailNode : public Node
{
public:
TailNode() {}
virtual ~TailNode() {}
virtual Node* insert(Data* data);
virtual void show() {}
private:
};
//
// If data comes to me, it must be inserted before me
// as I am the tail and NOTHING comes after me
Node* TailNode::insert(Data* data)
{
InternalNode* dataNode = new InternalNode(data, this);
return dataNode;
}
//
// Head node has no data, it just points
// to the very beginning of the list
class HeadNode : public Node
{
public:
HeadNode() {}
virtual ~HeadNode() { delete next; }
virtual Node* insert(Data* data);
virtual void show() { next->show(); }
private:
Node* next;
};

// As soon as the head is created
// it creates the tail
HeadNode::HeadNode() {
next = new TailNode;
}

// Nothing comes before the head so just
// pass the data on to the next node
Node* HeadNode::insert(Data* data)
{
next = next->insert(data);
return this;
}

// I get all the credit and do none of the work
class LinkedList
{
public:
LinkedList();
~LinkedList() { delete head; }
void insert(Data* data);
void showAll() { head->show(); }
private:
HeadNode* head;
};

// At birth, I create the head node
// It creates the tail node
// So an empty list points to the head which
// points to the tail and has nothing between
LinkedList::LinkedList()
{
head = new HeadNode;
}

// Delegate, delegate, delegate
void LinkedList::insert(Data* pData)
{
head->insert(pData);
}

// test driver program
void main()
{
Data* pData;
int val;

LinkedList ll;

// ask the user to produce some values
// put them in the list
while ( true )
{
std::cout << "What value (0 to stop)? ";
std::cin >> val;

if ( val == 0 )
break;

pData = new Data( val );
ll.insert( pData );
}

// now walk the list and show the data
ll.showAll();
return 0; // ll falls out of scope and is destroyed!
}
```

运行 LinkedList 程序时，一次输入一系列数值。这些值用作存储在每个链表节点中的数据。在输入完想要的所有值后，选择 0 以结束输入。链表中的节点将按升序数值显示，如本示例所示：

值是多少？(0 表示停止): 5
值是多少？(0 表示停止): 8
值是多少？(0 表示停止): 3
值是多少？(0 表示停止): 9
值是多少？(0 表示停止): 2
值是多少？(0 表示停止): 10
值是多少？(0 表示停止): 0
2
3
5
8
9
10

首先需要注意的是枚举常量（第 12 行），它提供三个常量值：kIsSmaller、kIsLarger 和 kIsSame。链表中可能存储的每个对象都必须支持 compare() 成员函数。这些常量是该函数返回的结果值。

Data 类在第 18-27 行创建，compare() 函数在第 31-39 行实现。Data 对象持有一个值，并可以与其他 Data 对象进行比较。它还支持 show() 成员函数以显示 Data 对象的值。

## 第 19 小时：在链表中存储信息

理解链表工作原理最简单的方法是逐步跟踪一个使用示例。在第 187 行，声明了主程序；在第 189 行，声明了一个指向 Data 对象的指针；在第 191 行，定义了一个链表。

创建链表时，将调用第 175 行的构造函数。构造函数中完成的唯一工作是分配一个 HeadNode 对象，并将该对象的地址赋给链表中持有的指针（第 177 行）。

分配 HeadNode 会调用第 146 行所示的 HeadNode 构造函数。这反过来又分配一个 TailNode，并将其地址赋给头节点的 next 指针。创建 TailNode 会调用第 116 行所示的 TailNode 构造函数，这是一个什么都不做的内联函数。

因此，仅通过在栈上分配一个链表这一简单操作，就创建了列表，创建了头节点和尾节点，并建立了它们之间的关系，如图 19.2 所示。

![](img/e7bbad32a33e10911531153662a0ffc4_296_0.png)

如果值不是 0，将创建一个新的 Data 对象并将其插入列表中（第 201–202 行）。

为便于说明，假设用户运行程序并输入值 15。这将调用第 202 行的 insert() 成员函数。

链表立即将插入对象的责任委托给其头节点。这将调用第 153 行的 insert() 函数。头节点立即将责任传递给其 next 变量所指向的任何节点。在此第一种情况下，它指向尾节点。（头节点诞生时，它创建了一个指向尾节点的链接。）这将调用第 125 行的 insert() 函数。

TailNode::insert() 知道交给它的对象必须立即插入其自身之前，因此新对象将被放置在列表中紧挨着其自身之前的

