# Application Use of Allocator

```
#include <memory>
#include <vector>
#include <map>
#include <cassert>
#include <boost/pool/pool_alloc.hpp>

int main() {
  // use default allocator
  std::vector<int> u;
  u.push_back(42);

  // explicitly specify default allocator
  std::vector<int, std::allocator<int>> v;
  static_assert(std::is_same_v<decltype(u), decltype(v)>);
  assert(u.get_allocator() == v.get_allocator());
  v.push_back(42);

  // specify an allocator type from Boost
  std::vector<int, boost::pool_allocator<int>> w;
  w.push_back(42);

  // explicitly specify default allocator
  std::map<int, long, std::less<int>,
    std::allocator<std::pair<const int, long>>> x;
  x.insert({1, 2});
}
```