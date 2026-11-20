
## 随机访问迭代器示例：不使用 Boost 的迭代器类 (3)

```cpp
template <class OtherT> bool operator>=(const array_iter<OtherT>& other) const {return ptr_ >= other.ptr_;}
private:
template <class> friend class array_iter;
T* ptr_; // pointer to array element
};
template <class T>
array_iter<T> operator+(typename array_iter<T>::difference_type n,
const array_iter<T>& iter) {return array_iter<T>(iter) += n;}
```

## 随机访问迭代器示例：使用 Boost 的迭代器类

```cpp
#include <boost/iterator/iterator_facade.hpp>
#include <type_traits>

// array element iterator
template <class T> class array_iter : public boost::iterator_facade<
array_iter<T>, T, boost::random_access_traversal_tag> {
public:
    using typename boost::iterator_facade<array_iter<T>, T,
        boost::random_access_traversal_tag>::reference;
    using typename boost::iterator_facade<array_iter<T>, T,
        boost::random_access_traversal_tag>::difference_type;
    array_iter(T* ptr = nullptr) : ptr_(ptr) {}
    template <class OtherT, class =
        std::enable_if_t<std::is_convertible_v<OtherT*, T*>>>
    array_iter(const array_iter<OtherT>& other) : ptr_(other.ptr_) {}
private:
    reference dereference() const {return *ptr_;}
    template <class OtherT> bool equal(const array_iter<OtherT>& other) const
    {return ptr_ == other.ptr_;}
    void increment() {++ptr_;}
    void decrement() {--ptr_;}
    void advance(difference_type n) {ptr_ += n;}
    difference_type distance_to(const array_iter& other) const
    {return other.ptr_ - ptr_;}
    template <class> friend class array_iter;
    friend class boost::iterator_core_access;
    T* ptr_; // pointer to array element
};
```

```cpp
#include <iostream>
#include <cassert>
#include "iterator_facade_1.hpp"

int main() {
    char buffer[] = "Hello, World!\n";
    std::size_t length = sizeof(buffer) - 1;
    array_iter<char> begin(buffer);
    array_iter<char> end(buffer + length);
    array_iter<const char> cbegin = begin;
    array_iter<const char> cend = end;
    assert(begin + length == end);
    assert(cbegin + length == end);
    for (auto i = cbegin; i != cend; ++i)
        {std::cout << *i << '\n';}
    array_iter<char> i(begin);
    array_iter<const char> ci(cbegin);
    // array_iter<char> j(cbegin); // ERROR
    i = begin;
    // i = ci; // ERROR
    ci = cbegin;
    ci = i;
}
```

## 第 5.1.5 节

### 杂项示例

```cpp
#include <iostream>
#include <limits>
#include <boost/math/constants/constants.hpp>

int main() {
    namespace bmc = boost::math::constants;

    std::cout.precision(std::numeric_limits<
        long double>::max_digits10);

    constexpr auto f_pi = bmc::pi<float>();
    constexpr auto d_pi = bmc::pi<double>();
    constexpr auto ld_pi = bmc::pi<long double>();

    std::cout << f_pi << '\n';
    std::cout << d_pi << '\n';
    std::cout << ld_pi << '\n';

    constexpr auto f_e = bmc::e<float>();
    constexpr auto d_e = bmc::e<double>();
    constexpr auto ld_e = bmc::e<long double>();

    std::cout << f_e << '\n';
    std::cout << d_e << '\n';
    std::cout << ld_e << '\n';
}
```

```cpp
#include <iostream>
#include <boost/math/constants/constants.hpp>

template <class Real>
Real area_of_circle(Real r) {
    namespace bmc = boost::math::constants;
    return bmc::pi<Real>() * r * r;
}

int main() {
    double r;
    while (std::cin >> r) {
        std::cout << area_of_circle(r) << '\n';
    }
}
```

## 任意精度阶乘计算

```cpp
1 #include <cmath>
2 #include <boost/multiprecision/gmp.hpp>
3 #include <iostream>
4
5 using boost::multiprecision::mpz_int;
6
7 mpz_int factorial(const mpz_int& n) {
8   mpz_int result = 1;
9   for (mpz_int i = n; i >= 2; --i) {
10    result *= i;
11  }
12   return result;
13 }
14
15 int main() {
16   std::cout << factorial(200) << '\n';
17 }
18
19 /* Output:
20 788657867364790503552363213932185062295135977687173263294
21 742533244359449963403342920304284011984623904177212138919
22 638830257642790242637105061926624952829931113462857270763
23 317237396988943922445621451664240254033291864131227428294
24 853277524242407573903240321257405579568660226031904170324
25 062351700858796178922227896237038973747200000000000000000
26 0000000000000000000000000000000000000000
27 */
```

## multi_array 示例

```cpp
#include <boost/multi_array.hpp>
#include <iostream>
#include <iomanip>

int main() {
    using Array2 = boost::multi_array<int, 2>;
    int num_rows = 5;
    int num_cols = 7;
    Array2 a(boost::extents[num_rows][num_cols]);
    for (int row = 0; row < num_rows; ++row) {
        for (int col = 0; col < num_cols; ++col) {
            a[row][col] = num_cols * row + col;
        }
    }
    Array2 b(a);
    assert(b.shape()[0] == num_rows && b.shape()[1] == num_cols);
    Array2 c;
    c.resize(boost::extents[b.shape()[0]][b.shape()[1]]);
    c = b;
    for (int row = 0; row < num_rows; ++row) {
        for (int col = 0; col < num_cols; ++col) {
            if (col) {std::cout << ' ';}
            std::cout << std::setw(2) << c[row][col];
        }
        std::cout << '\n';
    }
}
```

## 基于 multi_array 的二维数组类（续）

```cpp
1 #include <boost/multi_array.hpp>
2 #include <iostream>
3 #include <iomanip>
4
5 template <class T>
6 class array2 {
7 public:
8     using value_type = T;
9     array2(int num_rows = 0, int num_cols = 0) :
10         a_(boost::extents[num_rows][num_cols]) {}
11     array2(const array2& other) : a_(other.a_) {}
12     array2& operator=(const array2& other) {
13         if (this != &other) {
14             a_.resize(boost::extents[other.a_.shape()[0]][
15                 other.a_.shape()[1]]);
16             a_ = other.a_;
17         }
18         return *this;
19     }
20     int num_rows() const {return a_.shape()[0];}
21     int num_cols() const {return a_.shape()[1];}
22     const value_type& operator()(int row, int col) const
23         {return a_[row][col];}
24     value_type& operator()(int row, int col) {return a_[row][col];}
25 private:
26     using array = boost::multi_array<T, 2>;
27     array a_;
28 };
29 template <class T>
30 std::ostream& operator<<(std::ostream& out, const array2<T>& a) {
31     auto width = out.width();
32     for (int row = 0; row < a.num_rows(); ++row) {
33         for (int col = 0; col < a.num_cols(); ++col) {
34             if (col) {out << ' ';}
35             out << std::setw(width) << a(row, col);
36         }
37         out << '\n';
38     }
39     return out;
40 }
41
42 int main() {
43     array2<int> a(5, 7);
44     for (int row = 0; row < a.num_rows(); ++row) {
45         for (int col = 0; col < a.num_cols(); ++col) {
46             a(row, col) = a.num_cols() * row + col;
47         }
48     }
49
50     array2<int> b(a);
51     std::cout << "a:\n" << std::setw(2) << a;
52     std::cout << "b:\n" << std::setw(2) << b;
53 }
```

## 程序选项示例

```cpp
#include <iostream>
#include <string>
#include <boost/program_options.hpp>

int main(int argc, char** argv) {
    namespace po = boost::program_options;
    po::options_description desc("Allowed options");
    desc.add_options()
        ("help,h", "Print help information.")
        ("count,c", po::value<int>()->default_value(1), "Specify count.")
        ("file,f", po::value<std::string>(), "Specify file name.");
    po::variables_map vm;
    try {
        po::store(po::parse_command_line(argc, argv, desc), vm);
        po::notify(vm);
    } catch (po::error& e) {
        std::cerr << "usage:\n" << desc << '\n';
        return 1;
    }
    if (vm.count("help")) {std::cout << desc << "\n"; return 1;}
    if (vm.count("file")) {
        std::cout << "file: " << vm["file"].as<std::string>() << '\n';
    }
    if (vm.count("count")) {
        std::cout << "count: " << vm["count"].as<int>() << '\n';
    }
    return 0;
}
```

## 有理数示例

```cpp
#include <iostream>
#include <cassert>
#include <boost/rational.hpp>
#include <exception>

int main() {
    using boost::rational;
    const rational<int> zero;
    rational<int> three(3);
    rational<int> ninth(1, 9);
    rational<int> third(1, 3);
    auto result = three * ninth;
    assert(result == third);
    try {
        std::cout << three / zero << '\n';
    } catch (const boost::bad_rational& e) {
        std::cout << "bad rational " << e.what() << '\n';
    }
    // rational<int> x(1.5); // ERROR: no matching call
    // result = 3.0; // ERROR: no matching call
    result = 42;
    assert(result == rational<int>(42));
    std::cout << result << '\n';
}
```
