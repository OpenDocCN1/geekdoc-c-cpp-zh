

Person "父亲："
Person "母亲："

简单类与我们一直用来构建二叉树的Tree类非常相似。然而，在维护家谱时，我们不仅有兴趣记录一个人的祖先，还要记录他的或她的后代。我们想要跟踪性别信息，以便使用该程序的人能够区分母系和父系亲属。例如，如上所示并不满足此需求。因此，我们按如下方式修改它：

```
enum Gender { male, female }
class Person
{
    string name;
    Gender gender;
    vector<Person *> parents;
    vector<Person *> children;
};
```

我们现在有一个"节点"，可以有任意数量的子女和任意数量的父母。因为每个人最多只有两个父母，所以parents向量的大小永远不会超过两个。

我们可以通过添加构造函数和多个成员函数来使Person类更加有用。方法

```
Person *addChild(string name, Gender g);
```

创建一个具有指定名称和性别的Person对象，将指向创建对象的指针添加到"this"Person对象的children向量中，并将p返回给调用者。另一个方法

```
Person *addChild(Person *p);
```

将指向已创建Person对象的指针添加到"this"Person对象的children向量中。这两个成员函数都记录了父亲'F'和母亲'M'有一个名为"Charlie"的孩子这一事实：

```
Person ("John", male);
Person ("Mary", female);
```

```
Person *pChild = e.addChild("Chris", male);
f.addChild("John");
```

还有一个方法

```
void AddParent(Person *p);
```

用于记录一个人是另一个人的父母这一事实。该类还有一个重载的流运算符，它使用类似MFC的`<<`运算符输出Person对象中的数据。图19-5显示了可用于访问类对象中各种成员信息的类。这些附加函数可以在程序清单的第29-34行中看到。

## 程序19-5

```
// This program uses a generalization of binary trees to build
// genealogy trees.
// Author: ...
// ...
#include <iostream>
// ...
using namespace std;
// ...
// Person class represents a person participating in a genealogy.
class Person : public CObject {
    // ...
    string name;
    Gender gender;
    vector<Person *> parents;
    vector<Person *> children;
    void addParent(Person *p);
public:
    Person(string name = "Noname", Gender g);
    // ...
    Person *addChild(Person *p);
    // ...
    Person *getParent(int k);
    // ...
    friend ostream & operator << (ostream &out, Person p);
    // ...
    // Member functions for getting various Person info
    string getName() { return name; }
    // ...
    int getNumParents() { return parents.size(); }
    // ...
    int getNumChildren() { return children.size(); }
    // ...
    Person *getParent(int k);
    Person *getChild(int k);
```

```
34: Person *getParent(int k){
35: }
36:
37: ///////////////////////////////////
38: //*Create a child with specified name and gender, and *
39: //* Add the new child to the list of children for this person *
40: ////////////////////////////////////
41: Person *Person::addChild(string name, Gender g){
42:
43: Person *child = new Person(name, g);
44: child->addParent(this); // I am a parent of this child
45: children.push_back(child); // This is one of my children
46: return child;
47: }
48:
49: ///////////////////////////////////
50: //* Add a child to the list of children for this person *
51: ////////////////////////////////////
52: Person *Person::addChild(Person* child){
53:
54: child->addParent(this); // I am a parent of this child
55: children.push_back(child); // This is one of my children
56: return child;
57: }
58:
59: ///////////////////////////////////
60: //* Returns a pointer to the specified parent *
61: ////////////////////////////////////
62: Person *Person::getParent(int k)
63:
64: {
65: if (k < 0 || k >= parents.size())
66: {
67     cout << "Error indexing parents vector." << endl;
68     exit(1);
69   }
70   return parents[k];
71 }
72
73 // *********************************************************************
74 // Returns a pointer to a specified child
75 // *********************************************************************
76 Person *Person::getChild(int k)
77 {
78   if (k < 0 || k >= children.size())
79   {
80     cout << "Error indexing children's vector." << endl;
81     exit(1);
82   }
83   return children[k];
84 }
85
86 // *************************************************************
87 // overloaded stream output operator
88 // *************************************************************
89 ostream & operator<<(ostream & out, Person p)
90 {
91   out << "operator name = " << p.name << " >> " << endl;
92   if (p.mom != NULL)
93     out << "mom = " << p.mom->name << endl;
94   for (int k = 0; k < p.parents.size(); k++)
95   {
96     out << *it << " p_parents[k]->name = " << ";";
97     if (p_parents[k]->size > 0)
98         out << *it << " p_parents[k]->name = " << ";";
99         for (int i = 0; i < p_parents[k]->size; i++)
100             out << *it << " children[" << i << "]->name = " << ";";
101         for (int k = 0; k < p_parents[k]->size; i++)
102             out << *it << " p_parents[k]->name = " << ";";
103     }
104     if (p_children[k]->size > 0)
105         out << *it << " children[" << k << "]->name = " << ";";
106         for (int i = 0; i < p_children[k]->size; i++)
107             out << *it << " children[" << i << "]->name = " << ";";
108     return out;
109 }
```

```
int main(int argc, char** argv)
{
    // here are the people
    Person adam("Adam", male);
    Person eve("Eve", female);
    Person cain("Cain", male);
    Person abel("Abel", male);
    // Adam and Eve are parents of Abel
    Person *pabel = eve.addChild(new Person("Abel", male));
    adam->addChild(pabel);
    // Abel and Joan are parents of Kisoy
    Person *pkisoy = joan.addChild(new Person("Kisoy", female));
    pabel->addChild(pkisoy);
}
```

// Output all the people.
cout << "Here are all the people:" << endl;
for (k = 0; k < people.getSize(); k++)
    cout << " " << people[k] << endl;
cout << endl;

// Print parents of Mary.
cout << "Mary's parents are:" << endl;
for (k = 0; k < people.getSize(); k++)
    if (strcmp(people[k].getParentName(), "Mary") == 0)
        cout << " " << people[k].getName() << endl;

return 0;

# 程序输出

```
Here are all the people:
<person name = "Adam">
    <children>
        <person name = "Bob" />
        <person name = "Joe" />
    </children>
</person>
<person name = "Bob">
    <children>
        <person name = "Mary" />
        <person name = "John" />
    </children>
</person>
<person name = "Joe">
    <children>
        <person name = "Kim" />
    </children>
</person>
<person name = "Mary">
    <children>
    </children>
</person>
<person name = "John">
    <children>
    </children>
</person>
<person name = "Kim">
    <children>
    </children>
</person>
Mary's parents are:
    Mother: Joe
    Father: Bob
```

## 复习题与练习

### 填空题与简答题

- 1. 二叉树中的第一个节点称为_______。
- 2. 二叉树节点的左指针和右指针指向该节点的_______。
- 3. 没有子节点的节点称为_______。

- 4. ______是树的一个完整分支，从某个特定节点向下。
- 5. 与______的三种常见遍历类型是______。
- 6. 二叉树与链表在哪些方面相似？

- 7. 三叉树类似于二叉树，只不过三叉树中的每个节点最多可以有三个子节点。三叉树有一个左子节点、一个中子节点和一个右子节点。编写一个可用于表示三叉树节点的TreeNode声明的类似物。

```
struct TreeNode
{
    int value;
    TreeNode *leftChild;
    TreeNode *middleChild;
    TreeNode *rightChild;
    ...
};
```

仅列出所有指向一百个子节点的指针是不可接受的。

### 算法工作台

- 9. 为三叉树提出一个遍历过程traverse的定义，并给出实现该遍历的伪代码。
- 10. 为三叉树提出一个后序遍历的定义，并给出实现该后序遍历的伪代码。
- 11. 当你尝试为三叉树定义中序遍历的概念时，会遇到什么问题？
假设树数据存储在二叉树中，但与二叉搜索树不同，对存储的数据不做任何顺序维护。给出一个名为search的函数的算法，该函数

