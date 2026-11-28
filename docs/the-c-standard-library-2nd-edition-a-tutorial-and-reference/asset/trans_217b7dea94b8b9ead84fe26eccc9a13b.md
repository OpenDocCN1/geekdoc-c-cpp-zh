
// print all elements
for (auto ptr : whoMadeCoffee) {
    cout << *ptr << " ";
}
cout << endl;

// overwrite a name again
*pNico = "Nicolai";

// print all elements again
for (auto ptr : whoMadeCoffee) {
    cout << *ptr << " ";
}
cout << endl;

// print some internal data
cout << "use_count: " << whoMadeCoffee[0].use_count() << endl;
}

在包含定义 shared_ptr 类的 <memory> 后，声明并初始化了两个表示指向字符串的指针的 shared_ptr：

```
shared_ptr<string> pNico(new string("nico"));
shared_ptr<string> pJutta(new string("jutta"));
```

请注意，由于接受单个指针作为参数的构造函数是 explicit 的，因此这里不能使用赋值符号，因为这被视为隐式转换。不过，也可以使用新的初始化语法：

```
shared_ptr<string> pNico = new string("nico"); // ERROR
shared_ptr<string> pNico(new string("nico")); // OK
```

你也可以在这里使用便捷函数 make_shared()：

```
shared_ptr<string> pNico = make_shared<string>("nico");
shared_ptr<string> pJutta = make_shared<string>("jutta");
```

这种创建方式更快且更安全，因为它只使用一次而不是两次内存分配：一次用于对象，一次用于 shared pointer 用于控制对象的共享数据（详情见第 5.2.4 节，第 95 页）。

或者，你可以先声明 shared pointer，稍后再分配一个新指针。但是，不能使用赋值运算符，而必须使用 reset()：

```
shared_ptr<string> pNico4;
pNico4 = new string("nico"); // ERROR: no assignment for ordinary pointers
pNico4.reset(new string("nico")); // OK
```

以下两行演示了使用 shared pointer 就像使用普通指针一样：

```
(*pNico)[0] = 'N';
pJutta->replace(0, 1, "J");
```

使用运算符 *，你可以获取 pNico 引用的对象并将其首字符赋值为大写 'N'。使用运算符 ->，你可以访问 pJutta 引用的对象的成员。因此，这里的成员函数 replace() 允许你替换子字符串（详情见第 13.3.7 节，第 706 页）。

![](img/8a9501e41ef5a1a81950dd243b7e272b_107_0.png)

### 图 5.1. 使用 shared_ptrs

接下来，我们将两个指针多次插入到 vector<> 类型的容器中（详情见第 7.3 节，第 270 页）。容器通常会创建所传元素的副本，因此如果直接插入字符串，我们会插入字符串的副本。但是，因为我们传递的是指向字符串的指针，所以这些指针被复制，容器现在包含对同一对象的多个引用。这意味着，如果我们修改对象，容器中该对象的所有出现都会被修改。因此，在替换字符串 pNico 的值后

```
*pNico = "Nicolai";
```

此输出的所有出现现在都引用新值，如图 5.1 所示，并根据程序的相应输出：

```
Jutta Jutta Nico Jutta Nico
Jutta Jutta Nicolai Jutta Nicolai
use_count: 4
```

输出的最后一行是对 vector 中第一个 shared pointer 调用 use_count() 的结果。use_count() 返回 shared pointer 所引用对象的当前所有者数量。如你所见，我们有 vector 中第一个元素所引用对象的四个所有者：pJutta 以及插入到容器中的它的三个副本。

在程序结束时，当字符串的最后一个所有者被销毁时，shared pointer 会为其引用的对象调用 delete。这种删除不一定非要在作用域结束时发生。例如，将 nullptr（详情见第 3.1.1 节，第 14 页）赋值给 pNico，或调整 vector 的大小使其仅包含前两个元素，都会删除用 nico 初始化的字符串的最后一个所有者。

## 定义删除器

我们可以声明自己的删除器，例如，在删除引用的对象之前打印一条消息：

```
shared_ptr<string> pNico(new string("nico"),
                         [](string* p) {
                             cout << "delete " << *p << endl;
                             delete p;
                         });
```

```
...
pNico = nullptr;        // pNico does not refer to the string any longer
whoMadeCoffee.resize(2);  // all copies of the string in pNico are destroyed
```

在这里，我们将一个 lambda（详情见第 3.1.10 节，第 28 页）作为 shared_ptr 构造函数的第二个参数传递。以这种方式声明 pNico 后，当字符串的最后一个所有者被销毁时，lambda 函数会被调用。因此，对前面程序进行此修改后，将打印

```
delete Nicolai
```

如前所述，在所有语句之后调用 resize() 时会打印此内容。如果我们先更改 vector 的大小，然后将 nullptr 或另一个对象赋值给 pNico，效果也相同。

shared_ptr<> 的另一个示例应用，请参见第 7.11 节，第 388 页，了解元素如何由两个容器共享。

## 处理数组

请注意，shared_ptr 提供的默认删除器调用 delete，而不是 delete[]。这意味着默认删除器仅适用于 shared pointer 拥有通过 new 创建的单个对象的情况。不幸的是，为数组创建 shared_ptr 是可能的，但是错误的：

```
std::shared_ptr<int> p(new int[10]);        // ERROR, but compiles
```

因此，如果你使用 new[] 创建对象数组，就必须定义自己的删除器。你可以通过传递一个函数、函数对象或 lambda 来实现，该函数对传递的普通指针调用 delete[]。例如：

```
std::shared_ptr<int> p(new int[10],
                               [](int* p) {
                                   delete[] p;
                               });
```

你也可以使用为 unique_ptr 官方提供的辅助工具，它以 delete[] 作为删除器（详情见第 5.2.5 节，第 106 页）：

```
std::shared_ptr<int> p(new int[10],
                               std::default_delete<int[]>());
```

但是，请注意，shared_ptr 和 unique_ptr 处理删除器的方式略有不同。例如，unique_ptr 只需将相应的元素类型作为模板参数传递，即可提供拥有数组的能力，而对于 shared_ptr 则不可能：

```
std::unique_ptr<int[]> p(new int[10]); // OK
```

```
std::shared_ptr<int[]> p(new int[10]); // ERROR: does not compile
```

此外，对于 unique_ptr，你需要指定第二个模板参数来指定自己的删除器：

```
std::unique_ptr<int,void(*)(int*)> p(new int[10],
 [](int * p) {
 delete [] p;
 });
```

还要注意，shared_ptr 不提供 operator []。对于 unique_ptr，存在针对数组的偏特化，它提供 operator [] 而不是 operator * 和 operator ->。这种差异的原因是 unique_ptr 针对性能和灵活性进行了优化。详情见第 5.2.8 节，第 114 页。

## 处理其他销毁策略

当最后一个所有 shared pointer 之后的清理工作不是删除内存时，你必须指定自己的删除器。你可以将其理解为指定自己的销毁策略。

作为第一个示例，假设我们希望在对临时文件的最后一个引用被销毁时删除该文件。可以这样做：

```
// util/sharedptr2.cpp
```

```
#include <string>
#include <fstream> // for ofstream
#include <memory> // for shared_ptr
#include <cstdio> // for remove()

class FileDeleter
{
private:
    std::string filename;
public:
    FileDeleter (const std::string& fn)
        : filename(fn) {
    }
    void operator () (std::ofstream* fp) {
        fp->close(); // close file
        std::remove(filename.c_str()); // delete file
    }
};

int main()
{
    // create and open temporary file:
    std::shared_ptr<std::ofstream> fp(new std::ofstream("tmpfile.txt"),
                                      FileDeleter("tmpfile.txt"));
    ... 
}
```

在这里，我们用新创建的输出文件初始化一个 shared_ptr（详情见第 15.9 节，第 791 页）。传递的 FileDeleter 确保当此 shared_ptr 的最后一份副本失去对该输出流的所有权时，该文件会使用标准 C 函数 remove()（在 <cstdio> 中提供）被关闭和删除。因为 remove() 需要文件名，我们将其作为参数传递给 FileDeleter 的构造函数。

我们的第二个示例演示了如何使用 shared_ptr 处理共享内存。8

```
// util/sharedptr3.cpp

#include <memory> //for shared_ptr
#include <sys/mman.h> //for shared memory
#include <fcntl.h>
#include <unistd.h>
#include <cstring> //for strerror()
#include <cerrno> //for errno
#include <string>
#include <iostream>

class SharedMemoryDetacher
{
public:
    void operator () (int* p) {
        std::cout << "unlink /tmp1234" << std::endl;
        if (shm_unlink("/tmp1234") != 0) {
            std::cerr << "OOPS: shm_unlink() failed" << std::endl;
        }
    };
};

std::shared_ptr<int> getSharedIntMemory (int num)
{
    void* mem;
    int shmfd = shm_open("/tmp1234", O_CREAT|O_RDWR, S_IRWXU|S_IRWXG);
    if (shmfd < 0) {
        throw std::string(strerror(errno));
    }
}
```

8 处理共享内存有多种依赖于系统的方法。这里使用了标准 POSIX 方式，即 shm_open() 和 mmap()，这需要调用 shm_unlink() 来释放（持久的）共享内存。
