
} });
 transfer.start();
 }

在此合规解决方案中，死锁是不可能的，因为锁永远不会被无限期地持有。如果当前对象的锁已被获取但第二个锁不可用，则会释放第一个锁，并且线程会休眠指定的时间，然后再次尝试获取锁。

使用此锁定策略的代码行为与使用传统监视器锁的同步代码类似。ReentrantLock 还提供多种其他功能。例如，当另一个线程已经持有锁时，tryLock() 方法会立即返回 false。此外，java.util.concurrent.locks.ReentrantReadWriteLock 类具有多读者/单写者语义，当某些线程需要锁来写入信息而其他线程需要锁来并发读取信息时，它非常有用。

## 不合规代码示例（不同的锁顺序，递归）

以下不可变 WebRequest 类封装了服务器接收到的 Web 请求：

```java
// Immutable WebRequest
public final class WebRequest {
  private final long bandwidth;
  private final long responseTime;

  public WebRequest(long bandwidth, long responseTime) {
    this.bandwidth = bandwidth;
    this.responseTime = responseTime;
  }

  public long getBandwidth() {
    return bandwidth;
  }

  public long getResponseTime() {
    return responseTime;
  }
}
```

每个请求都关联一个响应时间，以及完成请求所需的网络带宽测量值。

此不合规代码示例监控 Web 请求，并提供用于计算处理传入请求所需的平均带宽和响应时间的例程。

```java
public final class WebRequestAnalyzer {
    private final Vector<WebRequest> requests = new Vector<WebRequest>();

    public boolean addWebRequest(WebRequest request) {
        return requests.add(new WebRequest(request.getBandwidth(),
                request.getResponseTime()));
    }

    public double getAverageBandwidth() {
        if (requests.size() == 0) {
            throw new IllegalStateException("The vector is empty!");
        }
        return calculateAverageBandwidth(0, 0);
    }

    public double getAverageResponseTime() {
        if (requests.size() == 0) {
            throw new IllegalStateException("The vector is empty!");
        }
        return calculateAverageResponseTime(requests.size() - 1, 0);
    }

    private double calculateAverageBandwidth(int i, long bandwidth) {
        if (i == requests.size()) {
            return bandwidth / requests.size();
        }
        synchronized (requests.elementAt(i)) {
            bandwidth += requests.get(i).getBandwidth();
            // Acquires locks in increasing order
            return calculateAverageBandwidth(++i, bandwidth);
        }
    }

    private double calculateAverageResponseTime(int i, long responseTime) {
        if (i == -1) {
            return responseTime / requests.size();
        }
        synchronized (requests.elementAt(i)) {
            responseTime += requests.get(i).getResponseTime();
            // Acquires locks in decreasing order
            return calculateAverageResponseTime(--i, responseTime);
        }
    }
}
```

监控应用程序围绕 `WebRequestAnalyzer` 类构建，该类使用 `requests` 向量维护 Web 请求列表，并包含 `addWebRequest()` setter 方法。任何线程都可以通过调用 `getAverageBandwidth()` 和 `getAverageResponseTime()` 方法来请求所有 Web 请求的平均带宽或平均响应时间。

这些方法通过在向量的各个元素（Web 请求）上持有锁来使用细粒度锁定。这些锁允许在计算仍在进行时添加新请求。因此，当方法返回结果时报告的统计数据是准确的。

不幸的是，此不合规代码示例容易发生死锁，因为这些方法的同步区域中的递归调用以相反的数值顺序获取内置锁。也就是说，`calculateAverageBandwidth()` 从索引 0 到 `requests.size() - 1` 请求锁，而 `calculateAverageResponseTime()` 则从 `index requests.size() - 1` 到 0 请求锁。由于递归，两种方法都不会释放先前获取的锁。当两个线程以不按顺序的方式调用这些方法时，就会发生死锁，因为一个线程调用 `calculateAverageBandwidth()`，而另一个线程在任一方法执行完毕之前调用 `calculateAverageResponseTime()`。

例如，当向量中有 20 个请求，并且一个线程调用 `getAverageBandwidth()` 时，该线程会获取向量中第一个元素 `WebRequest` 0 的内置锁。同时，如果第二个线程调用 `getAverageResponseTime()`，它会获取向量中最后一个元素 `WebRequest` 19 的内置锁。因此，会发生死锁，因为两个线程都无法获取继续其计算所需的所有锁。

请注意，`addWebRequest()` 方法也与 `calculateAverageResponseTime()` 存在竞争条件。在遍历向量时，可以向向量添加新元素，从而使先前计算的结果无效。可以通过在向量的最后一个元素（当其至少包含一个元素时）上加锁，然后再在该元素上插入来防止此竞争条件。

## 合规解决方案

在此合规解决方案中，两个计算方法以相同的顺序获取和释放锁，从向量中的第一个 Web 请求开始。

```java
public final class WebRequestAnalyzer {
    private final Vector<WebRequest> requests = new Vector<WebRequest>();

    public boolean addWebRequest(WebRequest request) {
        return requests.add(new WebRequest(request.getBandwidth(),
                request.getResponseTime()));
    }

    public double getAverageBandwidth() {
        if (requests.size() == 0) {
            throw new IllegalStateException("The vector is empty!");
        }
        return calculateAverageBandwidth(0, 0);
    }

    public double getAverageResponseTime() {
        if (requests.size() == 0) {
            throw new IllegalStateException("The vector is empty!");
        }
        return calculateAverageResponseTime(0, 0);
    }

    private double calculateAverageBandwidth(int i, long bandwidth) {
        if (i == requests.size()) {
            return bandwidth / requests.size();
        }
        synchronized (requests.elementAt(i)) {
            // Acquires locks in increasing order
            bandwidth += requests.get(i).getBandwidth();
            return calculateAverageBandwidth(++i, bandwidth);
        }
    }

    private double calculateAverageResponseTime(int i, long responseTime) {
        if (i == requests.size()) {
            return responseTime / requests.size();
        }
        synchronized (requests.elementAt(i)) {
            // Acquires locks in increasing order
            responseTime += requests.get(i).getResponseTime();
            return calculateAverageResponseTime(++i, responseTime);
        }
    }
}
```

因此，当一个线程正在计算平均带宽或响应时间时，另一个线程无法干扰或引起死锁。每个线程必须首先在第一个 Web 请求上同步，这在任何先前的计算完成之前都无法发生。

在 addWebRequest() 中对向量的最后一个元素加锁是不必要的，原因有二。首先，所有方法都按递增顺序获取锁。其次，对向量的更新会反映在计算结果中。

## 风险评估

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK07-J | 低 | 可能 | 高 | P3 | L3 |

## 自动检测

某些静态分析工具可以检测对此规则的违反。

## 相关指南

- CERT C 安全编码标准 CON35-C. 通过按预定义顺序加锁来避免死锁
- MITRE CWE CWE-833. 死锁

## 参考文献

- [JLS 2005] 第 17 章，线程和锁
- [Halloway 2000]

## LCK08-J. 确保在异常条件下释放主动持有的锁

异常条件可能会绕过锁的释放，从而导致死锁。

根据 Java API [API 2006]:

> ReentrantLock 由最后成功锁定但尚未解锁它的线程拥有。当锁未由另一个线程拥有时，调用 lock 的线程将返回并成功获取锁。

因此，任何线程中未释放的锁都将阻止其他线程获取同一锁。程序必须在异常条件下释放所有主动持有的锁。用于方法和块同步的类对象的内置锁会在异常条件下（例如线程异常终止）自动释放。

## 不合规代码示例（受检异常）

此不合规代码示例使用 ReentrantLock 保护资源，但在对打开的文件执行操作时发生异常时未能释放锁。当抛出异常时，控制权转移到 catch 块，对 unlock() 的调用无法执行。
