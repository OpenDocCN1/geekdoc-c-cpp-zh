

示例 17.22 展示了函数式编程风格的解决方案。非阻塞的 `filter()` 函数会立即返回一个 QFuture 类型的值。你可以将其发送给 QFutureWatcher 以监控计算进度。

### 示例 17.22 src/threads/PrimeThreads/primeserver.cpp

```
{ ... }
void PrimeServer::doConcurrent() {
    QThreadPool::globalInstance()->setMaxThreadCount(m_numThreads);
    m_primes.clear();
    m_primes << 2;
    for (m_nextNumber = 3; m_nextNumber<=m_highestPrime;
         m_nextNumber += 2) {
        m_primes << m_nextNumber;
    }
    m_generateTime = m_timer.elapsed();
    qDebug() << m_generateTime << "Generated "
             << m_primes.length() << " numbers";
    connect(&m_watcher, SIGNAL(finished()), this,
            SLOT(handleWatcherFinished()));
    m_watcher.setFuture(
    QtConcurrent::filter(m_primes, isPrime));
}

void PrimeServer::handleWatcherFinished() {
    int numPrimes = m_primes.length();
    int msecs = m_timer.elapsed();
    QString result =
        QString("%1 thread pool %2 primes in %4/%3 milliseconds"
                "(%5% in QtConcurrent.)").arg(m_numThreads)
                .arg(numPrimes).arg(msecs).arg(msecs-m_generateTime)
                .arg(100.0 * msecs-m_generateTime / msecs);
    QString r2 = QString(" %1 kps/").arg(numPrimes / msecs);
    qDebug() << result << r2;
    m_watcher.disconnect(this);
    emit results(result + r2);
    m_isRunning = false;
}
```

- 1. 用于监控进度的 QFutureWatcher。
- 2. 非阻塞的原地 `filter()` 返回一个 QFuture。

## 17.2.3 并发 Map/Reduce 示例

回顾第 9.10 节中的康威生命游戏，我们将使用 QtConcurrent::mapReduce() 算法并行化计算。为此，我们必须首先将难题分解为更小的片段。我们将每个片段定义为 LifeSlice，如示例 17.23 所示。

### 示例 17.23 src/threads/lifeslice.h

```
[ ... ]
struct LifeSlice {
    LifeSlice() {};
    LifeSlice(QRect r, QImage i) : rect(r), image(i) {}
    QRect rect;
    QImage image;
};
[ ... ]
```

LifeSlice 由一个 QImage 和一个 QRect 组成，QRect 指示该片段来自哪个位置。这是映射函数的参数和返回类型（示例 17.24）。不要在 LifeSlice 中使用 QPixmap。14

### 示例 17.24 src/threads/lifemainwindow.cpp

```
[ ... ]
struct LifeFunctor : public std::unary_function<LifeSlice, LifeSlice> {
    LifeSlice operator() (LifeSlice slice);
};
LifeSlice LifeFunctor::operator() (LifeSlice slice) {
    QRect rect = slice.rect;
    QImage image = slice.image;
    QImage next = QImage(rect.size(), QImage::Format_Mono);
    next.fill(DEAD);
    int h = rect.height(); int w = rect.width();
    for (int c=0; c<w; ++c) {
        for (int r=0; r<h; ++r) {
            int x = rect.x() + c;
            int y = rect.y() + r;
            bool isAlive = (image.pixelIndex(x, y) == ALIVE);
            int nc = neighborCount(image, x, y);
            if (isAlive && nc == 3)
                next.setPixel(c, r, ALIVE);
            if (isAlive) continue;
            if (nc == 2 || nc == 3)
                next.setPixel(c,r, ALIVE);
        }
    }
    slice.image = next;
    return slice;
}
```

14 此限制在第 17.2 节中有所讨论。通常，在 GUI（主）线程之外使用 QPixmap 是不安全的。

### 1 映射函数

从标准库模板 unary_function 派生一元函数对象 LifeFunctor，可为我们的函子提供额外的类型“特征”，通用算法使用这些特征来获取函子的参数和返回类型。该函子定义了一个 operator()，它接受一个 LifeSlice 参数并返回一个 LifeSlice 值。

映射函数的返回类型必须是示例 17.25 中所示归约函数的（第二个）参数类型。

### 示例 17.25 src/threads/life/mainwindow.cpp

```
[ ... ]
void stitchReduce(QImage& next, const LifeSlice&slice) {
    if (next.isNull())
        next = QImage(boardSize, QImage::Format_Mono);
    QPainter painter(next);
    painter.drawImage(slice.rect.topLeft(), slice.image);
}
```

1 将图像的一部分绘制到另一张图像上。

归约函数必须以某种方式汇总每个工作线程生成的部分结果，并将它们重新组装成一个连贯的 QImage。与拼贴练习一样，映射函数使用高级 QPainter API 将一张图像绘制到另一张图像上，从而避免了对单个像素赋值进行嵌套循环的需要。

示例 17.26 中的主循环必须将问题分解为更小的片段，将它们发送到 QtConcurrent::blockingMappedReduced()，并将结果发送到 LifeWidget。

### 示例 17.26 src/threads/life/lifemainwindow.cpp

```
[ ... ]

void LifeMainWindow::calculate() {
    int w = boardSize.width();
    // This might not be optimal, but it seems to work well...
    int segments = QThreadPool::globalInstance()->maxThreadCount() * 2;
    int ws = w / segments;
    LifeFunctor functor;
    while (m_running) {
        QApplication::processEvents();
        m_numGenerations++;
        QList<LifeSlice> slices;
        for (int cx = 0; cx < segments; ++cx) {
            int tx = cx * ws;
            QRect rect(tx, 0, ws, boardSize.height());
            LifeSlice slice(rect, m_current);
            slices << slice;
        }
        m_current = QtConcurrent::blockingMappedReduced(slices, functor,
            stitchReduce, QtConcurrent::UnorderedReduce );
        m_lifeWidget->setImage(m_current);
    }
}
```

- 1. 片段的宽度。
- 2. 映射函子。
- 3. 确保 GUI 仍然响应。
- 4. 分解为更小的片段。
- 5. 将片段添加到集合中以进行并行处理。
- 6. 并行执行工作。stitchReduce 可以在每个片段准备好时对其调用。

在此循环中需要调用 qApp->processEvents()，以便主事件循环能够接收和处理其他 GUI 事件。如果注释掉该行并尝试运行应用程序，你会发现一旦计算开始，就无法停止或退出。

在 1024 x 768 的棋盘上，使用四个线程时，该程序可达到 10 帧/秒（fps），而使用一个线程时仅为 4fps。虽然不到 4 倍的提升，但使用更大的生命棋盘时，你可能会观察到更好的改进。请记住，每计算完一代后都有一个无法避免的同步点。

## 17.3 练习：QThread 和 QtConcurrent

- 1. 不使用 QtConcurrent，编写一个多线程的生命游戏示例，其中 LifeServer 创建并管理 LifeWorker 线程（最多 QThreadPool::maxThreadCount() 个），并将计算分发到这些线程以获得更快的速度。允许用户从 QSpinBox 设置线程数量。使用 QMutex 或 QReadWriteLock 同步对共享数据的访问。以示例 17.14 中的 PrimeThreads 生产者-消费者示例为指南，并重用第 17.2.4 节生命示例中所需的任何代码。图 17.7 显示了一个可能的 UML 高级设计。

![](img/12fdd2321a174fc4308428425c32fe0d_566_0.png)

图 17.7 多线程生命 UML

- 2. 从第 17.2.2 节所示的应用程序开始，向 GUI 添加一个进度条，该进度条可使用任一算法工作。

- 3. 在本练习中，你将重新探讨第 10.5.1 节介绍的一些图像处理技术，并跨多个线程并行应用它们，以生成随机拼贴画。编写一个应用程序，允许用户从磁盘选择所需数量的图像，然后使用 QtConcurrent 算法分发工作，将图像处理函数（如果合适，可带随机参数）随机应用于图像的随数量副本。

图像处理完成后，使用 QtConcurrent 算法随机缩小每个处理后的图像，并将它们绘制到最初空白图像（即拼贴画）中的随机位置。

拼贴画生成并保存到磁盘后，在屏幕上显示它。

图 17.8 使用 28 张照片制作，每张照片被复制一到五次，进行处理、缩放，并插入到一个（默认）640x480 图像中。最终拼贴画的大小可以（可选）通过命令行参数设置。

![](img/12fdd2321a174fc4308428425c32fe0d_567_0.png)

图 17.8 拼贴画示例

## 17.4 复习问题

- 1. 列出并解释至少两种父进程向子进程通信信息的机制。

- 2. 列出并解释至少两种线程之间相互同步的机制。

