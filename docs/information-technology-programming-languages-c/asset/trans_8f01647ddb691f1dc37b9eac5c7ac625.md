

在构造 binary_pred(*first1, *first2) 中按上下文转换为 bool 时能正确工作（第 7 条）。BinaryPredicate 始终将第一个迭代器的 value_type 作为其第一个参数，也就是说，在 T value 是签名一部分的那些情况下，它应能在构造 binary_pred(*first1, value) 中按上下文转换为 bool 时正确工作（第 7 条）。binary_pred 不得通过解引用的迭代器应用任何非常量函数。

8 [注：除非另有规定，接受函数对象作为参数的算法可以自由复制这些函数对象。对于对象标识很重要的程序员，应考虑使用指向未复制实现对象的包装器类，例如 reference_wrapper<T>（23.14.5），或某些等效解决方案。——注 结束]

9 当算法描述给出类似 *first1 == value 的表达式作为条件时，该表达式在布尔上下文中应求值为 true 或 false。

10 在算法描述中，运算符 + 和 - 用于某些不一定定义它们的迭代器类别。在这些情况下，a+n 的语义与以下内容相同：

```
X tmp = a;
advance(tmp, n);
return tmp;
```

而 b-a 的语义与以下内容相同：

```
return distance(a, b);
```

## 28.4 并行算法 [algorithms.parallel]

1 此序列描述了 C++ 程序可用于对容器和其他部分执行并行操作的组件。

### 28.4.1 术语和定义 [algorithms.parallel.defns]

1 并行算法是本文档中列出的带有名为 ExecutionPolicy 的模板参数的函数模板。

2 并行算法通过调用以下函数来访问通过其参数间接可访问的对象：

- (2.1) — 算法实例化所用迭代器类别的所有操作。
- (2.2) — 其规范要求的序列元素上的操作。
- (2.3) — 如果规范要求，在算法执行期间应用的用户提供的函数对象。
- (2.4) — 规范要求的那些函数对象上的操作。[注：参见 28.1。——注 结束]
- (2.5) — 实际模板参数的随机访问迭代器的操作（根据 27.2.7），由模板参数名 RandomAccessIterator 暗示。
- (2.6) — 序列元素上的 swap 函数（根据 28.7.1.1 中指定的前置条件）。
- (2.7) — 用户提供的 Compare 函数对象。
- — 示例结束]

这些函数在此称为元素访问函数。[示例：sort 函数可能会调用以下元素访问函数：

### 28.4.2 对用户提供的函数对象的要求 [algorithms.parallel.user]

1 除非另有规定，作为 Predicate、BinaryPredicate、Compare、UnaryOperation、BinaryOperation、BinaryOperation1、BinaryOperation2 类型的对象传入并行算法的函数对象，以及用于类似重载的那些并行算法的运算符（这些重载可通过使用指定的默认谓词或操作进行调用形成，如适用），不得直接或间接通过其参数修改对象，也不得依赖所提供对象的标识。

### 28.4.3 执行策略对算法执行的影响 [algorithms.parallel.exec]

1 并行算法具有名为 ExecutionPolicy（23.19）的模板参数，用于描述这些算法的执行可以如何并行化以及它们如何应用元素访问函数。

2 除非另有说明，实现可以对序列中的元素（类型为 T）进行任意复制，前提是 `is_trivially_copy_constructible_v<T>` 和 `is_trivially_destructible_v<T>` 为 true。[注：这意味着用户提供的函数对象不应依赖此类序列参数的对象标识。对于这些函数对象的参数的对象标识很重要的用户，应考虑使用返回未复制实现对象的包装迭代器，例如 `reference_wrapper<T>`（23.14.5）或某些等效解决方案。——注 结束]

3 在使用类型为 `execution::sequenced_policy` 的执行策略对象调用的并行算法中，元素访问函数的调用全部发生在调用线程中。[注：这些调用不交错；参见 4.6。——注 结束]

4 在使用类型为 `execution::parallel_policy` 的执行策略对象调用的并行算法中，元素访问函数的调用可以在调用线程中执行，也可以在库为支持并行算法执行而隐式创建的线程中执行。如果由 `thread`（33.3.2）创建的线程提供并发前进保证（4.7.2），那么库隐式创建的线程将提供前进保证；否则，提供的前进保证由实现定义。在同一线程中执行的任何此类调用相互之间都是不确定排序的。[注：调用者有责任确保调用不会引入数据竞争或死锁。——注 结束]

[示例:]
```
int x[] = {0,1};
std::vector<int> v;
std::for_each(std::execution::par, std::begin(a), std::end(a), [&](int i) {
    v.push_back(i*2+1); // incorrect: data race
});
```

上述程序由于对容器 v 的不同步访问而存在数据竞争。——示例结束]

[示例:]
```
std::atomic<int> x{0};
int a[] = {1,2};
std::for_each(std::execution::par, std::begin(a), std::end(a), [&](int) {
    x.fetch_add(1, std::memory_order_relaxed);
    // spin wait for another iteration to change the value of x
    while (x.load(std::memory_order_relaxed) == 1) { } // incorrect: assumes execution order
});
```

上述示例取决于迭代的执行顺序，如果两个迭代在同一线程中按顺序执行，则不会终止。——示例结束]

[示例:]
```
int x = 0;
std::mutex m;
int a[] = {1,2};
std::for_each(std::execution::par, std::begin(a), std::end(a), [&](int) {
    std::lock_guard<std::mutex> guard(m);
    ++x;
});
```

上述示例同步对对象 x 的访问，确保其被正确递增。——示例结束]

5 在使用类型为 `execution::parallel_unsequenced_policy` 的执行策略调用的并行算法中，元素访问函数的调用可以在未指定的线程中以无序方式执行，并且在每个线程内部相互之间是无序的。这些线程要么是调用线程，要么是库隐式创建的线程；后者将提供弱并行前进保证。[注：这意味着多个函数对象调用可能在单个线程上交错，这覆盖了 4.6 中通常的保证，即函数执行不相互交错。——注 结束] 由于 `execution::parallel_unsequenced_policy` 允许元素访问函数的执行在单个线程上交错，因此阻塞同步（包括使用互斥量）存在死锁风险。因此，与 `execution::parallel_unsequenced_policy` 的同步受到以下限制：如果标准库函数被指定为与另一个函数调用同步，或者另一个函数调用被指定为与其同步，并且它不是内存分配或释放函数，则该标准库函数是非矢量化安全的。非矢量化安全的标准库函数不得由从 `execution::parallel_unsequenced_policy` 算法调用的用户代码调用。[注：实现必须确保标准库函数内部的同步不会阻止由具有弱并行前进保证的线程执行这些函数时的前进。——注 结束] [示例:

```
int x = 0;
std::mutex m;
int a[] = {1,2};
std::for_each(std::execution::par_unseq, std::begin(a), std::end(a), [&]() {
    std::lock_guard<std::mutex> guard(m); // incorrect: lock_guard constructor calls m.lock()
    ++x;
});
```

上述程序可能会在同一线程上导致两次连续调用 `m.lock()`（可能会死锁），因为不能保证函数对象的应用在不同线程上运行。——注 结束] [注：`execution::parallel_policy` 或 `execution::parallel_unsequenced_policy` 调用的语义允许实现因资源不足无法并行化算法调用时回退到顺序执行。——注 结束]

6 如果并行算法的调用使用库隐式创建的线程，那么调用线程将：

- (6.1) — 在这些库管理的线程完成时，带有前进保证委托（4.7.2）暂时阻塞，或
- (6.2) — 最终执行一个元素访问函数；

该线程将继续这样做，直到算法完成。[注：在此上下文中，带有前进保证委托的阻塞中，库创建的线程一旦完成了调用线程在逻辑上依赖的特定元素访问函数的执行，即被视为已完成执行。——注 结束]

7 使用实现定义类型的执行策略对象调用的并行算法的语义由实现定义。

### 28.4.4 并行算法异常 [algorithms.parallel.exceptions]

1 在并行算法执行期间，如果并行化需要临时内存资源且没有可用资源，则算法抛出 `bad_alloc` 异常。

2 在并行算法执行期间，如果元素访问函数的调用通过未捕获异常退出，则行为由 `ExecutionPolicy` 决定。

