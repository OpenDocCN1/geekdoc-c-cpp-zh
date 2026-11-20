

![](img/aa84ba351d82a9d82a66bc1df372151c_1191_0.png)

### 图 16-48 DVD 列表节点显示 info 的组件

这些成员变量都是 *私有* 的，不能直接访问。类 *dvdType* 的成员函数将帮助我们检查和/或设置特定组件的值。

假设指针——比如说，*current*——指向 DVD 列表中的一个节点（参见图 16-49）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1191_1.png)

### 图 16-49 指针 current 和 DVD 列表节点

现在：

```
current->info
```

指的是该节点的 info 部分。假设我们想知道存储在此节点中的 DVD 的标题是否与变量 title 指定的标题相同。表达式：

```
current->checkTitle(title)
```

如果存储在此节点中的 DVD 的标题与参数 title 指定的标题相同，则为 true，否则为 false。（请注意，成员函数 checkTitle 是一个返回值的函数。请参见类 dvdType 中的其声明。）

作为另一个示例，假设我们想将此节点的 copiesInStock 设置为 10。因为 copiesInStock 是一个私有成员，所以不能直接访问。因此，语句：

```
current->info.copiesInStock = 10; //illegal
```

是不正确的，并将生成编译时错误。我们必须按如下方式使用成员函数 setCopiesInStock：

```
current->info.setCopiesInStock(10);
```

现在我们知道如何访问存储在节点中的 DVD 的成员变量，让我们描述搜索 DVD 列表的算法。

```
while (not found)
   if the title of the current DVD is the same as the desired
      title, stop the search
   else
      check the next node
```

以下函数定义执行所需的搜索：

```
void dvdListType::searchDVDList(string title, bool& found,
   nodeType<dvdType>* current) const
{
   found = false; //set found to false
   current = first; //set current to point to the first node
                     //in the list
   while (current != nullptr && !found) //search the list
      if (current->info.checkTitle(title)) //the item is found
         found = true;
      else
         current = current->link; //advance current to
                                  //the next node
}//end searchDVDList
```

如果搜索成功，参数 found 设置为 true，参数 current 指向包含 DVD 信息的节点。如果不成功，found 设置为 false，current 将为 nullptr。

类 dvdListType 的其他函数定义如下：

```cpp
bool dvdListType::isDvdAvailable(string title) const
{
    bool found;
    nodeType<dvdType> *location;

    searchDVDList(title, found, location);

    if (found)
        found = (location->info.getNoOfCopiesInStock() > 0);
    else
        found = false;

    return found;
}
```

```cpp
void dvdListType::dvdCheckIn(string title)
{
    bool found = false;
    nodeType<dvdType> *location;

    searchDVDList(title, found, location); //search the list

    if (found)
        location->info.checkIn();
    else
        cout << "The store does not carry " << title
             << endl;
}
```

```cpp
void dvdListType::dvdCheckOut(string title)
{
    bool found = false;
    nodeType<dvdType> *location;

    searchDVDList(title, found, location); //search the list

    if (found)
        location->info.checkOut();
    else
        cout << "The store does not carry " << title
             << endl;
}
```

```cpp
bool dvdListType::dvdCheckTitle(string title) const
{
    bool found = false;
    nodeType<dvdType> *location;

    searchDVDList(title, found, location); //search the list

    return found;
}

void dvdListType::dvdUpdateInStock(string title, int num)
{
    bool found = false;
    nodeType<dvdType> *location;

    searchDVDList(title, found, location); //search the list

    if (found)
        location->info.updateInStock(num);
    else
        cout << "The store does not carry " << title
             << endl;
}

void dvdListType::dvdSetCopiesInStock(string title, int num)
{
    bool found = false;
    nodeType<dvdType> *location;

    searchDVDList(title, found, location);

    if (found)
        location->info.setCopiesInStock(num);
    else
        cout << "The store does not carry " << title
             << endl;
}

bool dvdListType::dvdSearch(string title) const
{
    bool found = false;
    nodeType<dvdType> *location;

    searchDVDList(title, found, location);

    return found;
}
```

```cpp
void dvdListType::dvdPrintTitle() const
{
    nodeType<dvdType>* current;
    current = first;
    while (current != nullptr)
    {
        current->info.printTitle();
        current = current->link;
    }
}
```

## 第 2 部分：客户组件

### 客户对象

客户对象存储有关客户的信息，例如名、姓、账户号以及客户租赁的 DVD 列表。

每个客户都是一个人。我们已经在示例 10-10（第 10 章）中设计了类 personType，并描述了对人名的必要操作。因此，我们可以从类 personType 派生类 customerType，并添加我们需要的其他成员。但是，首先，我们必须重新定义类 personType，以利用您所学的面向对象设计的新功能，例如运算符重载，然后再派生类 customerType。

回顾，类型为 personType 的对象的基本操作是：

- 1. 打印姓名。
- 2. 设置姓名。
- 3. 显示名。
- 4. 显示姓。

同样，类型为 customerType 的对象的基本操作是：

- 1. 打印姓名、账户号和租赁的 DVD 列表。
- 2. 设置姓名和账户号。
- 3. 租赁一张 DVD；即，将租赁的 DVD 添加到列表中。
- 4. 归还一张 DVD；即，从列表中删除租赁的 DVD。
- 5. 显示账户号。

客户组件的实现细节留作练习。（参见本章末尾的编程练习 14。）

### 主程序

我们现在将编写主程序来测试 DVD 对象。我们假设 DVD 的必要数据存储在一个文件中。我们将打开文件并创建 DVD 商店拥有的 DVD 列表。输入文件中的数据采用以下形式：

```
DVD title (that is, the name of the movie)
movie star1
movie star2
movie producer
movie director
movie production co.
number of copies
.
.
.
```

我们将编写一个函数 createDVDList，从输入文件读取数据并创建 DVD 列表。我们还将编写一个函数 displayMenu，以显示用户可以做出的不同选择，例如检入电影或检出电影。函数 main 的算法是：

- 1. 打开输入文件。
  - 如果输入文件不存在，退出程序。
- 2. 创建 DVD 列表（createDVDList）。
- 3. 显示菜单（displayMenu）。
- 4. 当未完成时
  - 执行各种操作。

打开输入文件很简单。让我们描述步骤 2 和 3，它们通过编写两个单独的函数：createDVDList 和 displayMenu 来完成。

createDVDList 此函数从输入文件读取数据并创建 DVD 链表。因为数据将从文件读取，并且输入文件已在函数 main 中打开，所以我们将输入文件指针传递给此函数。我们还将在函数 main 中声明的 DVD 列表指针传递给此函数。两个参数都是引用参数。接下来，我们读取每个 DVD 的数据，然后将 DVD 插入列表中。一般算法是：

- a. 读取数据并将其存储在 DVD 对象中。
- b. 将 DVD 插入列表。
- c. 对文件中每个 DVD 的数据重复步骤 a 和 b。

displayMenu 此函数告知用户该做什么。它包含以下输出语句：

- 1. 要检查商店是否携带特定 DVD
- 2. 要检出一张 DVD

