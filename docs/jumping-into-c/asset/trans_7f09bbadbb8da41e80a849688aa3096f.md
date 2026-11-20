

vector<int> a_vector( 10 );
a_vector.push_back( 10 ); // add a new element to the vector

向量将被调整大小，使其具有新的大小 11。

## 映射

我们之前已经稍微谈过映射的概念——取一个值并用它来查找另一个值。在编程中这种情况非常常见——例如实现一个电子邮件地址簿，通过姓名查找地址，通过账户号查找账户信息，或者允许用户登录游戏。

STL 提供了一种非常方便的映射类型，允许你指定键和值的类型。例如，一个用于存储简单电子邮件地址簿的数据结构，类似于你在上一章练习中可能创建的那个，可以这样实现：

```
#include <map>
#include <string>

using namespace std;

map<string, string> name_to_email;
```

在这里，我们需要告诉映射数据结构两种不同的类型——第一种类型 string 是用于键，第二种类型也是 string，是用于值，在这里是电子邮件地址。

STL 映射的一个绝佳特性是，当你实际使用映射时，可以使用与数组相同的语法！

要向映射中添加一个值，你可以像处理数组一样处理它，只不过不是使用整数，而是使用键类型：

```
name_to_email[ "Alex Allain" ] = "webmaster@cprogramming.com";
```

从映射中获取一个值几乎完全一样：

```
cout << name_to_email[ "Alex Allain" ];
```

这方便不方便！拥有使用数组的所有简单性，同时还能存储任何类型。更棒的是，与向量不同，你甚至不需要在使用 [] 运算符添加元素之前设置映射的大小。

你也可以轻松地从映射中删除项目。

假设你不再想给我发邮件——你可以使用 erase 方法将我从你的地址簿中移除：

```
name_to_email.erase( "Alex Allain" );
```

再见！

你也可以使用 size 方法检查映射的大小：

```
name_to_address.size();
```

你还可以使用 empty 方法检查映射是否为空：

```
if ( name_to_address.empty() )
{
    cout << "You have an empty address book. Don't you wish you hadn't deleted Alex?";
}
```

这与你实际使映射为空的方式（即 clear 方法）不应混淆：

```
name_to_address.clear();
```

顺便说一句，STL 容器使用一致的命名约定，因此你可以在向量和映射上都使用 clear、empty 和 size。

## 迭代器

除了存储数据和访问单个元素之外，有时你只想能够遍历特定数据结构中的每个项目。如果你使用的是数组或向量，可以使用数组的长度并读取每个单独的元素。但是映射呢？由于映射通常具有非数字键，因此不一定总能使用计数器变量遍历映射中的键。

为了解决这个问题，STL 有一个称为迭代器的概念；迭代器是一个变量，允许你按顺序访问任何给定数据结构中的每个元素，即使该数据结构通常不提供简单的方法来做到这一点。让我们先看看如何在向量上使用迭代器，然后再继续使用迭代器访问映射中的元素。基本思想是，迭代器存储你在数据结构中的位置，让你访问该位置的元素。然后你可以通过在迭代器上调用方法来移动到数据结构中的下一个元素。

声明迭代器需要一些不寻常的语法。以下是为整数向量声明迭代器的样子：

```
vector<int>::iterator
```

这种语法基本上表示你有一个 vector<int>，并且你想要一个适用于此类型的迭代器，因此有 ::iterator。那么如何使用迭代器呢？由于迭代器标记数据结构中的位置，你可以从该数据结构请求一个迭代器：

```
vector<int> vec;
vec.push_back ( 1 );
vec.push_back ( 2 );
vector<int>::iterator itr = vec.begin();
```

对 begin 方法的调用返回一个迭代器，让你访问向量的第一个元素。你可以将迭代器视为非常类似于指针——它让你谈论数据结构中元素的位置，或者你可以使用它来获取该元素。在这种情况下，你可以使用以下语法读取向量的第一个元素：

```
cout << *itr; // print out the first element of the vector
```

使用星号运算符，就像你使用指针一样。这应该说得通——迭代器是一种存储位置的方式，就像指针一样。

要获取向量的下一个元素，你需要递增你的迭代器：

```
itr++;
```

这告诉迭代器转到向量的下一个元素。

你也可以使用前缀运算符：

```
++itr;
```

这种方法在某些迭代器上略高效。

你可以通过将迭代器与结束迭代器进行比较来检查是否到达了迭代的末尾，你可以通过调用

```
vec.end();
```

所以要编写遍历整个向量的代码，你会这样写：

```
for ( vector<int>::iterator itr = vec.begin(); itr != vec.end(); ++itr )
{
     cout << *itr << endl;
}
```

这段代码表示：创建一个迭代器，获取整数向量的第一个元素；当迭代器不等于结束迭代器时，继续遍历向量。打印出每个元素。

我们可以对这个循环做一些小的改进。我们应该避免在每次循环中都调用 vec.end()：

```
vector<int>::iterator end = vec.end();
for ( vector<int>::iterator itr = vec.begin(); itr != end; ++itr )
{
     cout << *itr << endl;
}
```

43 原因是前缀运算符（++itr）在执行递增后返回表达式的值，而如果你使用后缀运算符（itr++），它必须返回 itr 的先前值，这意味着它需要保留旧值。前缀运算符已经拥有它需要返回的值，因为它拥有操作的结果。

顺便说一句，你实际上可以将多个变量放入 for 循环的第一部分，因此我们可以让这段代码更好一点：

```
for ( vector<int>::iterator itr = vec.begin(), end = vec.end(); itr != end;
      ++itr )
{
    cout << *itr << endl;
}
```

我们可以使用非常类似的方法来遍历映射。但是映射存储的不仅仅是一个值：它既有键也有值。你如何从迭代器中获取这些？当你解引用迭代器时，它有两个字段，first 和 second。first 字段是键，second 字段是值。

```
int key = itr->first; // get key from iterator
int value = itr->second; // get value from iterator
```

让我们看看一些以易读格式显示映射内容的代码：

```
void displayMap (map<string, string> map_to_print)
{
    for ( map<string, string>::iterator itr = map_to_print.begin(), end =
          map_to_print.end();
          itr != end;
          ++itr )
    {
        cout << itr->first << " --> " << itr->second << endl;
    }
}
```

这个映射显示代码与遍历向量的代码非常相似；唯一的真正区别是使用映射数据结构以及在迭代器上使用 first 和 second。

## 检查值是否在映射中

有时在使用映射时，你想能够检查给定的键是否已经存储在映射中。例如，如果你在地址簿中查找某人，你可能想知道那个人是否实际上不在地址簿中。如果你需要查看映射中是否存在某个值并在存在时检索它，映射上的 find 方法正是你想要的。find 方法返回一个迭代器，要么是持有给定键对象位置的迭代器，要么是如果未找到对象则返回结束迭代器。

```
map<string, string>::iterator itr = name_to_email.find( "Alex Allain" );
if ( itr != name_to_email.end() )
{
    cout << "How nice to see Alex again. His email is: " << itr->second;
}
```

另一方面，如果你使用普通的括号操作访问列表中不存在的映射元素：

```
name_to_email[ "John Doe" ];
```

那么如果该值不存在，映射会为你插入一个空元素。所以如果你真的

