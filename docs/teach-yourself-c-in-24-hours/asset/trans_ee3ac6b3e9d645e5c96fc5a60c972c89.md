

## 清单 23.1 续

```cpp
39:     return kIsSmaller;
40:   if (value > otherObject.value)
41:     return kIsLarger;
42:   else
43:     return kIsSame;
44: }
45:
46:   // Another class to put into the linked list
47:   // Again, every class in this linked
48:   // list must support two member functions:
49:   // Show (displays the value) and
50:   // Compare (returns relative position)
51:   class Cat
52:   {
53:   public:
54:     Cat(int newAge): age(newAge) {}
55:     ~Cat()
56:     {
57:       std::cout << "Deleting ";
58:       std::cout << age << " year old Cat.\n";
59:     }
60:     int compare(const Cat&);
61:     void show();
62:   void Cat::show()
63:   {
64:     std::cout << "This cat is ";
65:     std::cout << age << " years old\n";
66:   }
67:   private:
68:     int age;
69:   };
70:
71:   // compare is used to decide where in the list
72:   // a particular object belongs.
73:   int Cat::compare(const Cat& otherCat)
74:   {
75:     if (age < otherCat.age)
76:       return kIsSmaller;
77:     if (age > otherCat.age)
78:       return kIsLarger;
79:     else
80:       return kIsSame;
81:   }
82:
83:   // ADT representing the node object in the list
84:   // Every derived class must override insert and show
85:   template <class T>
86:   class Node
87:   {
88:   public:
89:     Node() {}
90:     virtual ~Node() {}
91:     virtual Node* insert(T* object) = 0;
92:     virtual void show() = 0;
93:   private:
94:   };
95:
96:   template <class T>
97:   class InternalNode: public Node<T>
98:   {
  public:
    ~InternalNode() { delete next; delete object; }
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
  Node<T>* InternalNode<T>::insert(T* newObject)
  {
    // is the new guy bigger or smaller than me?
    int result = object->compare(*newObject);
    switch(result)
    {
      // by convention if it is the same as me it comes first
      case kIsSame: // fall through
      case kIsLarger: // new object comes before me
      {
        InternalNode<T>* objectNode =
          new InternalNode<T>(newObject, this);
        return objectNode;
      }
      // it is bigger than I am so pass it on to the next
      // node and let HIM handle it.
      case kIsSmaller:
        next = next->insert(newObject);
        return this;
      return this; // appease MSC
  }
  // Tail node is just a sentinel
  template <class T>
  class TailNode : public Node<T>
  {
  public:
    TailNode() {}
    virtual ~TailNode() {}
    virtual Node<T>* insert(T * object);
    virtual void show() { }
  };
157: private:
158: };
159: 
160: // If object comes to me, it must be inserted before me
161: // as I am the tail and NOTHING comes after me
162: template <class T>
163: Node<T>* TailNode<T>::insert(T * object)
164: {
165: InternalNode<T>* objectNode =
166: new InternalNode<T>(object, this);
167: return objectNode;
168: }
169: 
170: // Head node has no Object, it just points
171: // to the very beginning of the list
172: template <class T>
173: class HeadNode : public Node<T>
174: {
175: public:
176: HeadNode();
177: virtual ~HeadNode() { delete next; }
178: virtual Node<T>* insert(T * object);
179: virtual void show() { next->show(); }
180: private:
181: Node<T> * next;
182: };
183: 
184: // As soon as the head is created
185: // it creates the tail
186: template <class T>
187: HeadNode<T>::HeadNode()
188: {
189: next = new TailNode<T>;
190: }
191: 
192: // Nothing comes before the head so just
193: // pass the Object on to the next node
194: template <class T>
195: Node<T>* HeadNode<T>::insert(T * object)
196: {
197: next = next->insert(object);
198: return this;
199: }
200: 
201: // I get all the credit and do none of the work
202: template <class T>
203: class LinkedList
204: {
205: public:
206: LinkedList();
207: ~LinkedList() { delete head; }
208: void insert(T * object);
209: void showAll() { head->show(); }
210: private:
211: HeadNode<T> * head;
212: };
213: 
214: // At birth, I create the head node
215: // It creates the tail node
216: // So an empty list points to the head which
217: // points to the tail and has nothing between
218: template <class T>
219: LinkedList<T>::LinkedList()
220: {
221:   head = new HeadNode<T>;
222: }
223:
224: // Delegate, delegate, delegate
225: template <class T>
226: void LinkedList<T>::insert(T* pObject)
227: {
228:   head->insert(pObject);
229: }
230:
231: // test driver program
232: int main()
233: {
234:   Cat* pCat;
235:   Data* pData;
236:   int val;
237:   LinkedList<Cat*> listofCats;
238:   LinkedList<Data*> listofData;
239:
240:   // ask the user to produce some values
241:   // put them in the list
242:   while (true)
243:   {
244:     std::cout << "What value (0 to stop)? ";
245:     std::cin >> val;
246:     if (!val)
247:       break;
248:     pCat = new Cat(val);
249:     pData = new Data(val);
250:     listofCats.insert(pCat);
251:     listofData.insert(pData);
252:   }
253:
254:   // now walk the list and show the Object
255:   std::cout << "\n";
256:   listofCats.showAll();
257:   std::cout << "\n";
258:   listofData.showAll();
259:   std::cout << "\n************\n\n";
260:   return 0; // The lists fall out of scope and are destroyed!
261: }
```

ParamList 程序会要求输入一系列值，这些值将用于设置 Cat 对象的年龄。随后，它使用相同的值来创建 Data 对象。这些对象将按其持有的整数值升序排序。以下是输入值为 5、13、2、9 和 7 时的运行输出：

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

**********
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

首先需要注意的是，它与第 19 课中的 LinkedList 程序有着惊人的相似之处。

最大的变化是，每个类声明和成员函数现在都前面加上了

```
template <class T>
```

这告诉编译器，你正在用一个类型来参数化这个列表，该类型将在你实例化列表时定义。例如，Node 类的声明现在变为

```
template <class T>
class Node
```

这表明 Node 本身不会作为一个类存在，而是你将实例化 Cat 的 Node 和 Data 对象的 Node。你实际传入的类型由 T 表示。

因此，InternalNode<T> 现在变为 InternalNode<T>（读作 "InternalNode of T"）。InternalNode<T> 不再指向一个 Data 对象和另一个 Node，而是指向一个 T（无论是什么类型的对象）和一个 Node<T>。你可以在第 113-114 行看到这一点。

请仔细查看第 124–146 行定义的 insert() 函数。逻辑完全相同，但以前我们使用的是特定类型（Data），而现在使用的是 T。因此，在第 124 行，参数是一个指向 T 的指针。随后，当我们实例化特定的列表时，编译器会将 T 替换为正确的类型（Data 或 Cat）。

重要的是，InternalNode 可以继续工作，而不关心实际类型。它知道要让对象自行比较。它不在乎 Cat 对象的比较方式是否与 Data 对象相同。事实上，我们可以重写此代码，使 Cat 对象不再保存年龄。我们可以让它们保存出生日期并即时计算相对年龄，而 InternalNode 丝毫不会在意。

## 使用模板项目

你可以像处理任何其他类型一样处理模板项目。你可以按引用或按值将它们作为参数传递，也可以按值或按引用将它们作为函数的返回值返回。

清单 23.2 中的 TemplateList 程序演示了如何传递模板对象。请将以下清单与清单 23.1 中的代码进行比较。

## 清单 23.2 TemplateList.cpp 的完整文本

```cpp
#include <iostream>

enum { kIsSmaller, kIsLarger, kIsSame};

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
        return kIsSmaller;
    if (value > otherObject.value)
```

