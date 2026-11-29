

但使用其他方式时，我们可以用非常自然的面向对象风格来调用这些函数：

```
extern struct database db;
db.update(load->id, loan->record);
```

这种技术并非 C 语言特有。它可以用于大多数支持函数指针的语言。

## 利用面向对象特性

在面向对象语言中，我们可以使用对象接缝（object seams）(40)。它们有一些很好的特性：

- 它们在代码中容易被注意到。
- 它们可以用于将代码分解为更小、更易理解的片段。
- 它们提供了更多灵活性。为测试引入的接缝在需要扩展软件时也可能很有用。

不幸的是，并非所有软件都能轻松迁移到对象，但在某些情况下，这比其他情况要容易得多。许多过程式语言已演变为面向对象语言。Microsoft 的 Visual Basic 语言直到最近才变成完全面向对象的，COBOL 和 Fortran 都有面向对象扩展，大多数 C 编译器也能编译 C++。

当你的语言提供向面向对象转型的选项时，你会有更多选择。第一步通常是使用封装全局引用 (339) 将你正在修改的部分置于测试之下。我们可以用它来摆脱本章前面 scan_packets 函数中存在的糟糕依赖情况。请记住，我们遇到的问题是 ksr_notify 函数：我们不希望在运行测试时它真的发送通知。

```
int scan_packets(struct mode_packet *packet, int flag)
{
    struct mode_packet *current = packet;
    int scan_result, err = 0;

    while(current) {
        scan_result = loc_scan(current->body, flag);
        if(scan_result && INVALID_PORT) {
            ksr_notify(scan_result, current);
        }
        ...
        current = current->next;
    }
    return err;
}
```

第一步是在 C++ 而非 C 下编译。这可能是一个小改动，也可能是一个大改动，具体取决于我们如何处理。我们可以不惜一切代价尝试将整个项目重新编译为 C++，也可以逐块进行，但这确实需要一些时间。

当代码能在 C++ 下编译时，我们可以先找到 ksr_notify 函数的声明，并将其包装在一个类中：

```
class ResultNotifier
{
public:
    virtual void ksr_notify(int scan_result,
                            struct mode_packet *packet);
};
```

我们也可以为该类引入一个新的源文件，并将默认实现放在那里：

```
extern "C" void ksr_notify(int scan_result,
                           struct mode_packet *packet);

void ResultNotifier::ksr_notify(int scan_result,
                                struct mode_packet *packet)
{
    ::ksr_notify(scan_result, packet);
}
```

请注意，我们并没有更改函数名或其签名。我们使用保留签名 (312) 来尽量减少出错的可能性。

接下来，我们声明一个 ResultNotifier 的全局实例，并将其放入源文件中：

```
ResultNotifier globalResultNotifier;
```

现在我们可以重新编译，并让错误告诉我们需要在哪里进行更改。因为我们将 ksr_notify 的声明放在了一个类中，编译器不再在全局作用域中看到它的声明。

这是原始函数：

```
#include "ksrlib.h"

int scan_packets(struct mode_packet *packet, int flag)
{
    struct mode_packet *current = packet;
    int scan_result, err = 0;

    while(current) {
        scan_result = loc_scan(current->body, flag);
        if(scan_result & INVALID_PORT) {
            ksr_notify(scan_result, current);
        }
        ...
        current = current->next;
    }
    return err;
}
```

为了让它现在能够编译，我们可以使用 extern 声明使 globalResultNotifier 对象可见，并用对象名作为前缀来修饰 ksr_notify：

```
#include "ksrlib.h"

extern ResultNotifier globalResultNotifier;
```

```
int scan_packets(struct mode_packet *packet, int flag)
{
  struct mode_packet *current = packet;
  int scan_result, err = 0;

  while(current) {
    scan_result = loc_scan(current->body, flag);
    if(scan_result & INVALID_PORT) {
      globalResultNotifier.ksr_notify(scan_result, current);
    }
    ...
    current = current->next;
  }
  return err;
}
```

此时，代码的工作方式相同。ResultNotifier 上的 ksr_notify 方法会委托给 ksr_notify 函数。这对我们有什么好处呢？嗯，目前还没有。下一步是找到一种设置方法，使我们可以在生产环境中使用这个 ResultNotifier 对象，在测试时使用另一个对象。实现此目的的方法有很多种，但一种能让我们朝这个方向更进一步的方法是再次使用封装全局引用 (339)，并将 scan_packets 放入另一个我们可以称之为 Scanner 的类中。

```
class Scanner
{
public:
    int scan_packets(struct mode_packet *packet, int flag);
};
```

现在我们可以应用参数化构造函数 (379) 并修改类，使其使用我们提供的 ResultNotifier：

```
class Scanner
{
private:
    ResultNotifier& notifier;
public:
    Scanner();
    Scanner(ResultNotifier& notifier);
    int scan_packets(struct mode_packet *packet, int flag);
};
```

```
// in the source file
Scanner::Scanner()
    : notifier(globalResultNotifier)
{}
```

```
Scanner::Scanner(ResultNotifier& notifier)
    : notifier(notifier)
{}
```

进行此更改后，我们可以找到使用 scan_packets 的位置，创建一个 Scanner 实例并使用它。

这些更改相当安全，也相当机械。它们不是面向对象设计的绝佳示例，但足以作为楔子来打破依赖，并允许我们在向前推进时进行测试。

## 一切皆面向对象

一些过程式程序员喜欢抨击面向对象；他们认为这是不必要的，或者认为其复杂性没有带来任何好处。但当你认真思考时，你会开始意识到所有过程式程序都是面向对象的；只是遗憾的是，其中许多只包含一个对象。要看清这一点，想象一个包含约 100 个函数的程序。以下是它们的声明：

```
...
int db_find(char *id, unsigned int mnemonic_id,
            struct db_rec **rec);
...
void process_run(struct gfh_task **tasks, int task_count);
...
```

现在想象一下，我们可以将所有声明放在一个文件中，并用类声明将其包围：

```
class program
{
public:
    int db_find(char *id, unsigned int mnemonic_id,
                struct db_rec **rec);
    ...
    void process_run(struct gfh_task **tasks, int task_count);
    ...
};
```

现在我们可以找到每个函数定义（这是其中一个）：

```
int db_find(char
            *id,
            unsigned int
            mnemonic_id,
            struct db_rec
            **rec)
{
    ...
}
```

并用类名作为前缀修饰其名称：

```
int program::db_find(char
                     *id,
                     unsigned int
                     mnemonic_id,
                     struct db_rec
                     **rec)
{
    ...
}
```

现在我们必须为程序编写一个新的 main() 函数：

```
int main(int ac, char **av)
{
    program the_program;
    return the_program.main(ac, av);
}
```

这会改变系统的行为吗？并没有。那只是一个机械过程，它完全保留了程序的含义和行为。旧的 C 系统实际上只是一个大对象。当我们开始使用 *封装全局引用 (339)* 时，我们正在创建新对象，并以更易于处理的方式细分系统。

当过程式语言具有面向对象扩展时，它们只是允许我们朝这个方向发展。这并不是深层的面向对象；只是使用足够的对象来为测试拆分程序。

当我们的语言支持 OO 时，除了提取依赖之外还能做什么？首先，我们可以逐步将其朝着更好的对象设计方向发展。一般来说，这意味着你需要将相关函数分组到类中，并提取大量方法，以便拆分纠缠的职责。有关此方面的更多建议，请参见第 20 章 *这个类太大了，我可不希望它变得更大*。

过程式代码不像面向对象代码那样为我们提供那么多选择，但我们可以在过程式遗留代码中取得进展。过程式语言提供的特定接缝对工作的难易程度有决定性影响。如果你使用的过程式语言有面向对象的后继语言，我建议向其转型。*对象接缝 (40)* 的用处远不止于让测试就绪。链接和预处理接缝对于让代码接受测试很有帮助，但除此之外，它们对改进设计帮助不大。

