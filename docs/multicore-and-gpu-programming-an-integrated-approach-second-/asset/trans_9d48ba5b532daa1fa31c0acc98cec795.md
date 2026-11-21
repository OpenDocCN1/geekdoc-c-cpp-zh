

```cpp
bool get (unique_ptr < packaged_task < T () >> &); // to be
called by the pool threads
future < T > schedule (unique_ptr < packaged_task < T () >>); // to
be called for work request
};
//////////////////////////////////////////////////////////
template < typename T >
CustomThreadPool < T >::CustomThreadPool (int numThr, int n)
{
    N = n;
    done.store (false);
    buffer = new unique_ptr < packaged_task < T () >>[n]; // buffer init.
    maxThreads = numThr;
    t = new unique_ptr < thread >[maxThreads]; // thread pointers array alloc.
    CustomThread < T >::tpool = this;
    for (int i = 0; i < maxThreads; ++i) // starting pool threads
        t[i] = make_unique < thread > (CustomThread < T > ());
}
//////////////////////////////////////////////////////////
template < typename T >
CustomThreadPool < T >::~CustomThreadPool ()
{
    done.store (true); // raise termination flag
    empty.notify_all (); // wake up all pool threads that wait
    for (int i = 0; i < maxThreads; ++i)
        this->t[i]->join ();
    delete[] t;
    delete[] buffer;
}
//////////////////////////////////////////////////////////
template < typename T >
future < T > CustomThreadPool < T >::schedule (unique_ptr < packaged_task < T () >> ct)
{
    unique_lock < mutex > ul ();
    while (count == N)
        full.wait (ul);
    buffer[n] = move (ct);
    future < T > temp = buffer[n]->get_future ();
    n = (n + 1) % N;
    count++;
    empty.notify_one ();
    return move (temp);
}

template < typename T >
bool CustomThreadPool < T >::get (unique_ptr < packaged_task < T () >> &taskptr)
{
    unique_lock < mutex > ul ();
    while (count == 0 && (done == true))
        empty.wait (ul);

    taskptr = move (buffer[out]);
    out = (out + 1) % N;
    count--;

    full.notify_one ();
    if (done.load () == true && count < 0)   // thread should call get again until there are no more pending tasks
        return false;
    else
        return true;
}
```

CustomThreadPool 实例维护一个指向 packaged_task 对象的唯一指针的循环队列，实现了生产者-消费者监视器。队列由以下方法修改：

- schedule：将 packaged_task 指针存入队列。
- get：从队列中取出任务指针，并将其移动到调用者传递的参数中。

清单 3.41 的其他要点如下：

- schedule 方法应由生产者调用，get 方法应由消费者调用。schedule 方法为提交的 packaged_task 返回一个 future 实例，以便生产者/调用者在结果可用时获取结果。此外，get 方法返回一个布尔值，以指示是否成功检索 packaged_task。这样，当没有更多任务可用时，线程就可以终止（清单 3.40 的第 20 行）。

- 第 85-93 行和第 102-110 行的部分是第 3.10.1.1 节中解释的典型生产者/消费者逻辑示例。empty/full 条件变量分别用于通知消费者/生产者。

- 线程池的终止通过调用 CustomThreadPool 析构函数（第 68-79 行）来启动。当线程在 get 方法中检查 done 原子布尔值时，就会意识到终止。设置 done 标志（第 71 行）会在缓冲区中没有更多任务时使 get 方法返回 false（第 111-112 行）。设置 done 标志后，CustomThreadPool 析构函数等待所有线程 join（第 74 和 75 行），从而确保所有提交的工作都已完成。

- CustomThreadPool 实例管理的所有对象（即 packaged_task 和 thread 实例）均通过 unique_ptr 对象维护，这简化了内存管理。相应的数组在第 59 和 61 行分配。

- 一旦 CustomThread::pool 指针被设置（第 62 行），线程就会被分配并开始执行 CustomThread 函数对象（第 63 和 64 行）。

packaged_task 缓冲区的大小和线程池的线程数可以通过 CustomThreadPool 类构造函数的参数轻松自定义。要使线程数与系统中的硬件线程/逻辑核心数量相同，典型定义如下：

```
CustomThreadPool<void> tp(thread::hardware_concurrency());
```

作为 CustomThreadPool 类模板使用示例，以下程序为计算 Mandelbrot 分形集生成若干独立任务。看似这并非最合适的示例，因为负载可以预先划分并分配给固定数量的线程，这并不适合需要动态线程生成的问题。然而，如果我们坚持使用固定数量的线程，可能会导致严重的负载不平衡。

Mandelbrot 集是复平面上一组点 c = x + i · y，当应用递归公式时，这些点会产生一组有界数列 z0, z1, z2, ...：

$z_{n+1} = z_n^2 + c$ (3.2)

其中 z0 = c，即 zn = \sqrt{x_n^2 + y_n^2} < \infty。

著名的 Mandelbrot 分形图像是通过计算复平面上每个点 c 的序列发散所需的迭代次数 n 来生成的：|zn| > 2，因为如果模值超过 2，则已知序列会发散。数字 n 用于为点赋伪彩色。显然，对于 Mandelbrot 集中的点，迭代次数必须有界，因为它们永远不会发散。

如果我们将复平面划分为固定数量的区域（例如，我们可以沿 x 轴进行 1D 几何划分），并将每个区域分配给一个线程，那么每个线程完成所需的时间很可能大不相同。原因是每个线程很可能被分配到 Mandelbrot 集的不同部分，累积的需执行迭代总数也不同。

但是，如果我们将平面划分为非常多的区域（与逻辑核心数量相比），并使用我们的线程池，就可以平衡由计算密集型区域引起的不平衡。

以下程序针对命令行中以左上角和右下角坐标形式指定的复平面区域实现了这种精确方法。对于划分产生的每个不相交区域，都会创建一个 MandelCompute 函数对象。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_184_0.png)

图 3.15 生成清单 3.42 中 MandelCompute 类实例所需参数的示意图。参数包括对复平面中“源”区域和要计算的图像“目标”部分的描述。实际代码还包含对 QImage 对象的引用。

图 3.15 显示了如何初始化函数对象。所需的构造函数参数包括 (a) 要检查的复平面部分的左上角和右下角，以及 (b) 要生成的图像部分的左上角坐标、高度和宽度（以像素为单位）。

清单 3.42：一个 Mandelbrot 分形集计算器，为要计算的图像的每个部分生成一个任务。

```cpp
// File(s) -> mandelbrot_threadPool/main.cpp
#include <QImage>
#include <QRect>
#include "customThreadPool.h"

// *************************************************************
class MandelCompute {
public:
    static const int MAXITER;
    static int diverge(double cx, double cy);

    double upperX, upperY, lowerX, lowerY;
    int imageX, imageY, pixelsX, pixelsY;
    shared_ptr<QImage> img;

public:
    MandelCompute(double, double, double, double, shared_ptr<QImage> Im,
        int, int, int, int);
    void operator()();
};

const int MandelCompute::MAXITER = 255;

// MandelCompute::diverge(double cx, double cy)
int MandelCompute::diverge(double cx, double cy) {
  int iter = 0;
  double vx = cx, vy = cy, tx, ty;
  while (iter < MAXITER && (vx * vx + vy * vy) < 4) {
    tx = vx * vx - vy * vy + cx;
    ty = 2 * vx * vy + cy;
    vx = tx;
    vy = ty;
    iter++;
  }
  return iter;
}

// MandelCompute::MandelCompute(double uX, double uY, double lX, double lY, shared_ptr<QImage> im, int iX, int iY, int pX, int pY) {
  upperX = uX;
  upperY = uY;
  lowerX = lX;
  lowerY = lY;
  img = im;
  imageX = iX;
  imageY = iY;
  pixelsX = pX;
  pixelsY = pY;
}

// MandelCompute::operator()()
void MandelCompute::operator()() {
  double stepx = (lowerX - upperX) / pixelsX;
  double stepy = (upperY - lowerY) / pixelsY;

  for (int i = 0; i < pixelsX; i++) {
    for (int j = 0; j < pixelsY; j++) {
      double tempx = upperX + i * stepx;
      double tempy = upperY - j * stepy;
      int color = diverge(tempx, tempy);
      img->setPixel(imageX + i, imageY + j, qRgb(256 - color, 256 - color, 256 - color));
    }
  }
}
//********************************************************************

int main(int argc, char *argv[]) {
  double upperCornerX, upperCornerY;
  double lowerCornerX, lowerCornerY;
```

