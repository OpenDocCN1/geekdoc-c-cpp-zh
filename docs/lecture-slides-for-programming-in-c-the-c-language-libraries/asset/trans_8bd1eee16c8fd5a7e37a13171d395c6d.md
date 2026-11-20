

## 基于 new 的分配器

```cpp
#include <new>
#include <type_traits>

template <class T>
struct allocator {
    using value_type = T;
    using propagate_on_container_move_assignment = std::true_type;
    using is_always_equal = std::true_type;
    allocator() noexcept {};
    allocator(const allocator&) noexcept {};
    template <class U> allocator(const allocator<U>&) noexcept {}
    ~allocator() {}
    T* allocate(std::size_t n);
    void deallocate(T* p, std::size_t n) const noexcept
    {::operator delete(p);}
};

template <class T>
T* allocator<T>::allocate(std::size_t n) {
    if (n > static_cast<std::size_t>(-1) / sizeof(T))
        throw std::bad_array_new_length();
    return static_cast<T*>(::operator new(n * sizeof(T)));
}

template <class T, class U>
inline bool operator==(const allocator<T>&, const allocator<U>&) noexcept
{return true;}

template <class T, class U>
inline bool operator!=(const allocator<T>&, const allocator<U>&) noexcept
{return false;}
```

- 考虑从固定大小缓冲区分配内存的简单分配器示例
- arena 类（名为 arena）提供从固定大小缓冲区分配内存，并满足某些规定的最小对齐要求
- 分配器类（名为 salloc）提供对特定 arena 实例的接口
- salloc 对象持有 arena 对象的指针（因此分配器是有状态的）
- arena 对象不尝试释放内存（即，deallocate 操作不执行任何操作）
- 分配器可能用于从栈上进行相对较小的分配（此时 arena 对象将是局部变量）
- 分配器在复制、移动和交换时始终传播（即，稍后定义的 POCMA、POCCA 和 POCS 均为 true）
- 两个分配器实例不一定相等

```cpp
#include <memory>
#include <cstddef>
#include <new>
template <std::size_t N, std::size_t Align = alignof(std::max_align_t)>
class arena {
public:
    arena() : ptr_(buf_) {}
    arena(const arena&) = delete;
    arena& operator=(const arena&) = delete;
    ~arena() = default;
    constexpr std::size_t alignment() const {return Align;}
    constexpr std::size_t capacity() const {return N;}
    constexpr std::size_t used() const {return ptr_ - buf_;}
    constexpr std::size_t free() const {return N - used();}
    template <std::size_t ReqAlign> void* allocate(std::size_t n);
    void deallocate(void* ptr, std::size_t n) {}
    void clear() {ptr_ = buf_;}
private:
    template <std::size_t ReqAlign>
    static char* align(char* ptr, std::size_t n, std::size_t max);
    alignas(Align) char buf_[N]; // storage buffer
    char* ptr_; // pointer to first unused byte
};
```

```cpp
template <std::size_t N, std::size_t Align>
template <std::size_t ReqAlign>
char* arena<N, Align>::align(char* ptr, std::size_t n, std::size_t max) {
    void* p = ptr;
    return static_cast<char*>(std::align(ReqAlign, n, p, max));
}

template <std::size_t N, std::size_t Align>
template <std::size_t ReqAlign>
void* arena<N, Align>::allocate(std::size_t n) {
    char* ptr = this->align<std::max(Align, ReqAlign)>(ptr_, n, free());
    if (!ptr) {throw std::bad_alloc();}
    ptr_ = ptr + n;
    return ptr;
}
```

```cpp
template <class T, std::size_t N, std::size_t Align = alignof(T)>
class salloc {
public:
    using value_type = T;
    using propagate_on_container_move_assignment = std::true_type;
    using propagate_on_container_copy_assignment = std::true_type;
    using propagate_on_container_swap = std::true_type;
    using is_always_equal = std::false_type;
    using arena_type = arena<N, Align>;
    salloc select_on_container_copy_construction() const {return *this;}
    template <class U> struct rebind {using other = salloc<U, N, Align>;};
    template <class T2>
    salloc(const salloc<T2, N, Align>& other) : a_(other.a_) {}
    salloc(arena_type& a) : a_(&a) {}
    ~salloc() = default;
    salloc(const salloc&) = default;
    salloc(salloc&& other) = default;
    salloc& operator=(const salloc&) = default;
    salloc& operator=(salloc&& other) = default;
    T* allocate(std::size_t n) {
        if (n > static_cast<std::size_t>(-1) / sizeof(T))
            throw std::bad_alloc();
        return static_cast<T*>(a_->template allocate<alignof(T)>(
            n * sizeof(T)));
    }
    void deallocate(T* p, std::size_t n)
        {return a_->deallocate(p, n * sizeof(T));}

private:
template <class T1, std::size_t N1, std::size_t A1, class T2,
std::size_t N2, std::size_t A2>
friend bool operator==(const salloc<T1, N1, A1>&,
const salloc<T2, N2, A2>&);
template <class, std::size_t, std::size_t> friend class salloc;
arena_type* a_; // arena from which to allocate storage
};

template <class T1, std::size_t N1, std::size_t A1, class T2, std::size_t N2,
std::size_t A2>
inline bool operator==(const salloc<T1, N1, A1>& a,
const salloc<T2, N2, A2>& b)
{return N1 == N2 && A1 == A2 && a.a_ == b.a_;}

template <class T1, std::size_t N1, std::size_t A1, class T2, std::size_t N2,
std::size_t A2>
inline bool operator!=(const salloc<T1, N1, A1>& a,
const salloc<T2, N2, A2>& b)
{return !(a == b);}
```

```cpp
#include <vector>
#include <list>
#include <iostream>
#include "salloc.hpp"

int main() {
    using alloc = salloc<int, 1024, sizeof(int)>;
    alloc::arena_type a;
    std::vector<int, alloc> v{{0, 1, 2, 3}, a};
    std::vector<int, alloc> w{{0, 2, 4, 6}, a};
    std::list<int, alloc> p{{1, 3, 5, 7}, a};
    std::cout << a.free() << '\n';
    v.push_back(42);
    for (auto&& i : v) {std::cout << i << '\n';}
    for (auto&& i : w) {std::cout << i << '\n';}
    for (auto&& i : p) {std::cout << i << '\n';}
    std::cout << a.free() << '\n';

    // std::vector<int, alloc> x(1024);
    // std::list<int, alloc> y;
    // ERROR: allocator cannot be default constructed
}
```

- 使用分配器的容器有时被称为分配器感知容器
- 开发分配器感知容器通常比开发不使用分配器的容器困难得多
- 分配器返回的指针类型不一定与元素类型的指针相同，这有时会使代码有些复杂
- 然而，实现分配器感知容器的大部分复杂性源于分配器传播问题

## std::allocator_traits 类模板

- 分配器旨在通过分配器用户（例如容器）间接通过特征类 std::allocator_traits 使用
- 声明：
  `template <class Alloc> struct allocator_traits;`
- allocator_traits 为容器使用的分配器提供统一接口
- 分配器类型的一些属性是可选的
- 在分配器类型未指定可选属性的情况下，allocator_traits 提供默认值
- `std::allocator_traits` 中的分配器属性用于控制分配器的横向传播
- 容器复制构造函数通过调用 `allocator_traits` 中的 `select_on_container_copy_construction` 获取新容器的分配器
- 容器移动构造函数始终通过移动传播分配器
- 容器复制赋值仅在 `allocator_traits` 中的 `propagate_on_container_copy_assignment` (POCCA) 为 true 时才替换（被复制到的容器中的）分配器
- 容器移动赋值仅在 `allocator_traits` 中的 `propagate_on_container_move_assignment` (POCMA) 为 true 时才替换（被移动到的容器中的）分配器
- 容器交换仅在 `allocator_traits` 中的 `propagate_on_container_swap` (POCS) 为 true 时才交换两个容器的分配器
- 如果 POCS 为 false，交换两个分配器不相等的标准库容器是未定义行为（因为交换不得使迭代器失效，而在这种情况下迭代器将不得不失效）

## Allocator-Traits 查询示例

```cpp
#include <memory>
#include <type_traits>
#include <boost/interprocess/managed_shared_memory.hpp>
#include <boost/interprocess/allocators/allocator.hpp>
#include <iostream>

template <class T> void print(std::ostream& out = std::cout) {
    out << std::is_same_v<typename T::pointer, typename T::value_type*> << ' '
        << std::is_same_v<typename T::const_pointer,
                          const typename T::value_type*> << ' '
        << T::is_always_equal::value << ' '
        << T::propagate_on_container_move_assignment::value << ' '
        << T::propagate_on_container_copy_assignment::value << ' '
        << T::propagate_on_container_swap::value << '\n';
}

int main() {
    namespace bi = boost::interprocess;
    print<std::allocator_traits<std::allocator<int>>>();
    print<std::allocator_traits<bi::allocator<int>,
              bi::managed_shared_memory::segment_manager>>>();
}

/* Output:
1 1 1 1 0 0
0 0 0 0 0 0
*/
```

