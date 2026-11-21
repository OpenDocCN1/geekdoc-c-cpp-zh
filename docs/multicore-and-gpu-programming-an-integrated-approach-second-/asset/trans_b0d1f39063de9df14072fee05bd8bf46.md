

if (counter > 0 || writersIn)
{
    int temp = in;
    writeflag[in] = false;
    in = (in + 1) % QUEUESIZE;
    counter++;
    c[temp].wait(ul);
}
}
readersIn++;

```
/********************************************************************
void Monitor::canWrite ()
{
    unique_lock < mutex > ul (1);
    while (counter == QUEUESIZE)
    quefull.wait(ul);

    if (counter > 0 || writersIn > 0 || readersIn > 0)
    {
    int temp = in;
    writeflag[in] = true;
    in = (in + 1) % QUEUESIZE;
    counter++;
    c[temp].wait(ul);
    }
    writersIn++;
}
```

```
/********************************************************************
void Monitor::finishedReading ()
{
    lock_guard < mutex > lg (1);
    readersIn--;
    if (readersIn == 0 && counter > 0)
    {
    c[out].notify_one(); // it must be a writer that is being...
    out = (out + 1) % QUEUESIZE;
    counter--;
    quefull.notify_one ();
    }
}
```

```
/********************************************************************
void Monitor::finishedWriting ()
{
    lock_guard < mutex > lg (1);
    writersIn--;
    if (counter > 0)
    {
        if (!writeflag[out])
        {
            while (counter > 0 && !writeflag[out])
            {
                c[out].notify_one();
                out = (out + 1) % QUEUESIZE;
                counter--;
            }
        }
        else
        {
            c[out].notify_one();
            out = (out + 1) % QUEUESIZE;
            counter--;
        }
        quefull.notify_all ();
    }
}
```

清单3.36中的监视器的其他主要要点如下：

- 所有请求进入其临界区的线程首先检查条件变量队列的状态以及当前在其临界区中的线程类型。
- 读取器线程仅在没有写入器在内部且条件变量队列为空⁸（counter == 0）时才被允许在canRead中继续。如果后者为假（第31行），这意味着至少有一个写入器在此线程之前处于服务顺序中。
- 写入器线程仅在条件变量队列为空且内部没有读取器或写入器时才被允许在canWrite中继续（第49行）。
- 如果第31行和第49行的条件为真，则使用c数组的一个元素阻塞线程，并将writeflag中的相应元素设置/重置，以指示写入器/读取器已被阻塞。
- 当调用finishWriting且条件变量队列不为空（counter > 0）时，将检查队列头部（由out指向）的线程类型（第81行）。如果第一个元素是读取器，则会发出信号给队列末尾或遇到第一个写入器之前的所有读取器（第83–88行）。否则，将唤醒一个写入器（第92–94行）。

以这种细粒度方法管理请求进入其临界区的线程的能力，为超出简单读取器–写入器场景的众多可能性打开了大门。例如，可以使用任意客观函数来评估哪个线程将继续执行（例如，基于优先级、货币考虑等）。一个合适的示例是多线程DBMS系统的情况，用于处理传入的客户端请求。这些请求可以根据客户端等级、请求紧急程度或任何其他一组标准进行排名。

## 3.11 异步线程

本节的名称似乎有些奇怪；难道线程不本应是异步的吗？标题实际指的是C++11标准库通过调用async模板函数以“后台模式”启动线程的能力。这些线程也被称为后台线程，尽管这也有点不准确。

async调用的效果是函数被“请求”异步运行，关键词是“请求”。实际发生的情况，即是否启动一个线程来执行调用者的任务，或者函数只是由同一线程执行，取决于库的实现。幸运的是，async函数有一个重载版本，允许程序员指定确切会发生什么。

有人可能会问，“这与直接使用thread类构造函数有什么不同？”主要区别在于，执行函数的结果可以显式返回给调用者，而我们迄今一直通过使用仿函数或引用参数隐式地做到这一点。

以下是async模板函数的一个简单示例：

清单3.37：使用“后台”线程的多线程平均值查找程序。

```
// File : aver_async0.cpp

#include <future>

double partialSum(vector<double>::iterator start, vector<double>::iterator end)
{
    double partialRes = 0;
    for(auto i=start; i<end; i++)
        partialRes += *i;

    return partialRes;
}
// -------------------------------------------------

int main(int argc, char **argv)
{
    ...
    vector<double> f[numThr];
    vector<double>::iterator localStart = data.begin();
    vector<double>::iterator localEnd;
    for(int i=0;i<numThr;i++)
    {
        localEnd=data.begin()+step;
        if(i==numThr-1) localEnd=data.end();
        f[i] = async(partialSum, localStart, localEnd);
        localStart += step;
    }
    for (int i = 0; i < numThr; i++) {
        res += f[i].get();
    }
    cout << "Average is " << res / N << endl;
    return 0;
}
```

上述代码与清单3.10中的代码执行相同的功能，但我们不必使用互斥量或显式等待线程终止。相反，对于我们进行的每个async调用——在以前启动线程的位置（第23行）——我们只是通过future对象保留对请求的“句柄”。future类模板实例（在第16行定义）用于查询“后台”线程的状态并获取被调用函数返回的任何内容。future模板参数指定预期的结果类型。

如第23行所示，async调用在参数方面与thread构造函数调用相同。因此，对象按值传递。如果我们希望按引用传递，则像往常一样需要ref()和cref()函数。如果需要执行方法，则第一个参数是方法的地址，第二个是将在其上调用该方法的对象，其余参数将传递给该方法。调用方法的不同语法可以在下面第25行看到：

清单3.38：清单3.37的变体，其中我们请求以后台线程执行方法。仅显示与清单3.37的区别。

```
// File : aver_async.cpp
using namespace std;
class Aver
{
private:
    vector < double >::iterator start_, end;
public:
    // pass iterators as constructor parameters
    Aver (vector < double >::iterator s, vector < double >::iterator e)
    : start_ (s), end (e) {}
    double partialSum ()
    {
...};
//
int main (int argc, char **argv)
{
    .
    for (int i = 0; i < numThr; i++)
    {
        localEnd = localStart + step;
        if (i == numThr - 1)
            localEnd = data.end ();
        Aver temp (localStart, localEnd);
        f[i] = async (&Aver::partialSum, temp); // temp is copied
        localStart += step;

        . . .
    }
}
```

上述两个清单都未能做的一件事是为async调用指定执行策略，即请求调用将如何执行。有两个选项：

- launch::async：强制生成新线程以执行函数。
- launch::deferred：不创建新线程。当调用者线程尝试通过future对象获取函数结果时，函数将被执行。这也称为惰性求值。

当未指定执行策略时，默认行为是特定于实现的。但是，如果需要多线程执行，则应将第一个选项显式作为async调用的第一个参数传递，例如，对于清单3.38，我们应该有：

```
f[i] = async (launch::async, &Aver::partialSum, temp); // temp is copied
```

future类支持的方法包括：

- get：阻塞直到函数执行并返回调用的结果，
- wait：阻塞调用线程直到结果可用，
- wait_for：阻塞调用线程特定的时间量或直到结果可用，
- wait_until：阻塞调用线程直到达到指定的时间点或直到结果可用。

带超时的wait_+方法将返回以下值之一：

- future_status::deferred：函数尚未被调用
- future_status::ready：结果已准备好。因此可以随后调用get()。
- future_status::timeout：结果不可用。

因此，例如，如果我们想要等待1秒，尝试获取到远程站点的套接字描述符，我们可以这样做：

```
future< int > f;
f = async (launch::async, getConn, ip, port); // launch a thread to try and get a connection
if ( f.wait_for( chrono::duration<int>( 1 ) ) == future_status::ready )
{ // duration casts to seconds
    int sockfd = f.get(); // retrieve the socket file descriptor
    . . .
}
```

