

```
void someFunction()    // may throw a validation
{                       // exception
    ...

    if (a validation test fails) {
        throw Validation_error();
    }
    ...
}
```

```
void doSomething()
{
    try {
        someFunction();    // may throw a validation
    }                    // exception

    catch (exception ex) { // catches all exceptions
        // in or derived from
        // the standard hierarchy
        cerr << ex.what();    // calls exception::what(),
        ...                // never
    }                    // Validation_error::what()
}
```

被调用的 `what` 版本是基类的版本，即使抛出的异常是 `Validation_error` 类型，且 `Validation_error` 重定义了该虚函数。这种切片行为几乎从来不是你想要的。

因此只剩下按引用捕获。按引用捕获不存在我们讨论过的任何问题。与按指针捕获不同，对象删除的问题不会出现，而且捕获标准异常类型也没有困难。与按值捕获不同，不存在切片问题，异常对象只被复制一次。

如果我们使用按引用捕获来重写最后一个示例，它看起来像这样：

```
void someFunction()    // nothing changes in this
{                       // function
    ...

    if (a validation test fails) {
        throw Validation_error();
    }
    ...
}
```

```
void doSomething()
{
    try {
        someFunction();        // no change here
    } catch (exception& ex) {  // here we catch by reference
        cerr << ex.what();     // instead of by value
        ...                    // now calls
    }                          // Validation_error::what(),
                               // not exception::what()
}
```

抛出点没有任何变化，catch 子句中唯一的变化是添加一个与符号。然而，这个微小的修改带来了巨大的不同，因为 catch 块中的虚函数现在按我们预期的方式工作：如果 `Validation_error` 中的函数重定义了 `exception` 中的函数，则会调用它们。当然，如果在处理程序中不需要修改异常对象，你不仅应该按引用捕获，还应该按常量引用捕获。

多么令人欣喜的巧合！如果你按引用捕获，就能绕过关于对象删除的问题（做也不行，不做也不行）；你可以避免切片异常对象；你保留了捕获标准异常的能力；并且限制了异常对象需要被复制的次数。你还在等什么？按引用捕获异常！

## 第14条：谨慎使用异常规范。

不可否认：异常规范很有吸引力。它们使代码更易于理解，因为它们明确说明了函数可能抛出什么异常。但它们不仅仅是花哨的注释。编译器有时能在编译期间检测到不一致的异常规范。此外，如果函数抛出的异常未在其异常规范中列出，则该故障会在运行时被检测到，并自动调用特殊函数 `unexpected`。因此，无论是作为文档辅助工具，还是作为对异常使用约束的强制机制，异常规范都似乎很有吸引力。

然而，美丽往往只是表面的。`unexpected` 的默认行为是调用 `terminate`，而 `terminate` 的默认行为是调用 `abort`，因此违反异常规范的程序的默认行为是停止。活动栈帧中的局部变量不会被销毁，因为 `abort` 在不执行此类清理的情况下关闭程序执行。因此，违反的异常规范是一场灾难，几乎绝不应该发生。

不幸的是，很容易编写导致这种可怕情况发生的函数。编译器只*部分*检查异常使用是否与异常规范一致。它们不检查的内容——语言标准*禁止*它们拒绝的内容（尽管它们可能会发出警告）——是对一个*可能*违反调用函数异常规范的函数的调用。

考虑一个没有异常规范的函数 `f1` 的声明。这样的函数可能抛出任何类型的异常：

```
extern void f1(); // might throw anything
```

现在考虑一个函数 `f2`，它通过其异常规范声明只抛出 `int` 类型的异常：

```
void f2() throw(int);
```

`f2` 调用 `f1` 是完全合法的 C++，即使 `f1` 可能抛出违反 `f2` 异常规范的异常：

```
void f2() throw(int)
{
    ...
    f1(); // legal even though f1 might throw
          // something besides an int
    ...
}
```

如果要将带有异常规范的新代码与缺乏此类规范的旧代码集成，这种灵活性是必不可少的。

因为你的编译器很乐意让你调用那些异常规范与包含调用的例程不一致的函数，并且这样的调用可能导致你的程序执行被终止，因此以一种最大限度减少此类不一致的方式编写软件非常重要。一个好的开始是避免在接受类型参数的模板上放置异常规范。考虑这个模板，它看起来确实似乎不会抛出任何异常：

```
// a poorly designed template wrt exception specifications
template<class T>
bool operator==(const T& lhs, const T& rhs) throw()
{
    return &lhs == &rhs;
}
```

此模板为所有类型定义了一个 `operator==` 函数。对于任何同类型对象对，如果对象具有相同的地址，则返回 `true`，否则返回 `false`。

此模板包含一个异常规范，声明从模板生成的函数不会抛出任何异常。但这不一定是真的，因为某些类型可能重载了 `operator&`（取地址运算符）。如果是这样，`operator&` 在从 `operator==` 内部调用时可能会抛出异常。如果发生这种情况，我们的异常规范就会被违反，然后就进入 `unexpected` 了。

这是一个更一般问题的具体示例，即无法了解模板类型参数抛出的异常的任何信息。我们几乎永远无法为模板提供有意义的异常规范，因为模板几乎总是以某种方式使用其类型参数。结论？模板和异常规范不兼容。

避免调用 `unexpected` 的第二种技术是，在调用自身缺乏异常规范的函数的函数上省略异常规范。这是简单的常识，但有一种情况容易被遗忘。那就是允许用户注册回调函数时：

```
// Function pointer type for a window system callback
// when a window system event occurs
typedef void (*CallBackPtr)(int eventXLocation,
                             int eventYLocation,
                             void *dataToPassBack);
```

```
// Window system class for holding onto callback
// functions registered by window system clients
class CallBack {
public:
    CallBack(CallBackPtr fPtr, void *dataToPassBack)
        : func(fPtr), data(dataToPassBack) {}
    void makeCallBack(int eventXLocation,
                      int eventYLocation) const throw();
private:
    CallBackPtr func;    // function to call when
                         // callback is made
    void *data;          // data to pass to callback
};                       // function
```

```
// To implement the callback, we call the registered function
// with event's coordinates and the registered data
void CallBack::makeCallBack(int eventXLocation,
                             int eventYLocation) const throw()
{
    func(eventXLocation, eventYLocation, data);
}
```

