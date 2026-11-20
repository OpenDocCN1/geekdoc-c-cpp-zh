

不仅简化了客户端交互，还为未来系统演进奠定了坚实基础，确保子系统可以在对整体架构影响最小的情况下进行修改或替换。

## 4.7 享元模式

享元模式通过在多个细粒度对象之间共享数据来解决最小化内存使用的挑战，因此特别适用于包含大量具有大量重叠状态的对象的系统。在高级 C++ 设计中，享元模式的应用需要仔细将对象状态分类为内部状态和外部状态。内部状态在所有对象之间共享且仅存储一次，而外部状态则由客户端代码在需要时提供。这种划分使得在处理成千上万甚至数百万共享公共属性的对象时，能够实现显著的内存节省。

享元模式的一个关键组件是享元工厂，它负责管理享元对象池。高级实现依赖于高效的数据结构，例如哈希映射或无序映射，以按内部状态对享元进行索引。在 C++ 中，这通常通过 std::unordered_map 实现，将表示内部状态的唯一键映射到相应的享元对象。工厂确保不会创建重复的享元，并且在可用时复用现有的享元。

以下代码示例展示了使用现代 C++ 实现的一个基本但健壮的享元工厂。Flyweight 类表示对象状态的共享部分，而 FlyweightFactory 管理对象的创建和检索。该示例使用 std::shared_ptr 处理共享所有权，确保仍有残留引用的享元不会被过早释放。

```
#include <iostream>
#include <memory>
#include <string>
#include <unordered_map>

// The intrinsic state of flyweights is encapsulated in this class.
class Flyweight {
private:
    std::string intrinsicState; // Shared among many objects
public:
    explicit Flyweight(const std::string& state)
        : intrinsicState(state) {}

    const std::string& getState() const {
        return intrinsicState;
    }

    // Operation taking extrinsic state as parameter.
    void operation(const std::string& extrinsicState) const {
        std::cout << "Flyweight with intrinsic state: "
                  << intrinsicState
                  << " handling extrinsic state: "
                  << extrinsicState << std::endl;
    }
};

// FlyweightFactory ensures that shared flyweights are created only once.
class FlyweightFactory {
private:
    std::unordered_map<std::string, std::shared_ptr<Flyweight>> flyweights;
public:
    std::shared_ptr<Flyweight> getFlyweight(const std::string& key) {
        auto it = flyweights.find(key);
        if (it != flyweights.end()) {
            return it->second;
        }

        auto flyweight = std::make_shared<Flyweight>(key);
        flyweights[key] = flyweight;
        return flyweight;
    }

    // For debugging and memory inspection
    size_t getFlyweightCount() const {
        return flyweights.size();
    }
};

int main() {
    FlyweightFactory factory;
    auto fly1 = factory.getFlyweight("shared_data");
    auto fly2 = factory.getFlyweight("shared_data");
    auto fly3 = factory.getFlyweight("other_data");

    fly1->operation("Context A");
    fly2->operation("Context B");
    fly3->operation("Context C");

    std::cout << "Total flyweights in use: " << factory.getFlyweightCount() << std::endl;
    return 0;
}
```

在上面的示例中，FlyweightFactory::getFlyweight 方法如果给定键已存在共享实例，则返回该实例，确保引用相同内部状态的多个对象不会重复内存。这种方法在图形应用程序等系统中特别有效，其中大量相似对象（例如森林中的树木、文本编辑器中的字符）可以共享形状、颜色或纹理等公共属性。

高级 C++ 设计采用额外技术进一步优化享元的使用。线程安全是其中一项考量。当多个线程并发请求享元时，工厂必须设计为防止数据竞争并确保一致的行为。一种方法是使用线程安全的数据结构，或使用锁包装对享元容器的访问。可以使用 C++17 的 std::shared_mutex 来允许多个并发读取器，并在必要时提供独占写入访问：

```
#include <shared_mutex>

class ThreadSafeFlyweightFactory {
private:
    std::unordered_map<std::string, std::shared_ptr<Flyweight>> flyweights;
    mutable std::shared_mutex mutex; // Allows multiple readers, single writer
public:
    std::shared_ptr<Flyweight> getFlyweight(const std::string& key) {
        {
            std::shared_lock<std::shared_mutex> readLock(mutex);
            auto it = flyweights.find(key);
            if (it != flyweights.end()) {
                return it->second;
            }
        }

        // Upgrade to unique lock for writing
        std::unique_lock<std::shared_mutex> writeLock(mutex);
        // Double-check to handle race conditions
        auto it = flyweights.find(key);
        if (it != flyweights.end()) {
            return it->second;
        }

        auto flyweight = std::make_shared<Flyweight>(key);
        flyweights[key] = flyweight;
        return flyweight;
    }
};
```

ThreadSafeFlyweightFactory 示例引入了共享互斥锁以平衡性能和正确性：如果享元已存在，多个线程可以并发读取，但任何给定时刻只有一个线程可以创建新的享元。这种模式在保持享元池完整性的同时，最大限度地减少了竞争。

享元实现中的另一种有用技术是将外部状态与存储的享元分离。由于享元封装了共享行为和数据，客户端在执行操作时可以将特定于上下文的参数（外部状态）传递给方法。这种分离必须仔细管理；在许多情况下，外部状态表示为轻量级结构甚至原始类型，以确保维护此信息的开销最小。在集成外部状态时，常见的做法是设计操作，使享元的内部状态保持不可变，并能抵御意外的副作用。

此外，开发人员可能会将享元模式与其他设计模式结合，以应对复杂需求。例如，将享元与组合模式集成可以实现树形结构，其中每个节点共享部分状态，从而同时实现层次化组织和内存效率。此外，将享元模式与缓存策略结合使用可以通过基于更复杂的键（有时通过哈希函数生成，甚至通过编译时常量计算）维护享元的快速访问表来加快查找速度。

使用享元优化内存使用也可能需要自定义内存分配器或池化机制，尤其是在对象创建和删除频繁发生时。在性能关键型系统中，频繁动态分配的开销可能非常显著，设计用于从预分配内存池提供享元的自定义分配器可以带来显著的性能改进。高级 C++ 开发人员可以利用 STL 中的分配器感知容器来无缝集成此类优化。

享元模式的有效性也受共享状态粒度的影响。过度热衷于通过合并本应保持独立的状态来进行共享，可能导致不希望的耦合，并使设计更难以理解或扩展。必须确保内部状态保持真正不可变，并且任何特定于上下文的变化都应通过外部传递。此外，是否使用享元模式的决定应基于性能分析：在内存消耗不是主要问题的场景中，增加的复杂性可能不足以证明其使用的合理性。

