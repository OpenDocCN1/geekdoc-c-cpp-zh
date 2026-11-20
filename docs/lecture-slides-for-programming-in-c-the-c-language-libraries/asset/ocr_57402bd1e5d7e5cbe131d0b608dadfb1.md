```
```cpp
#include <memory>
#include <vector>
#include <cassert>
#include <iostream>

struct Widget {
  Widget(int i_, const std::vector<int>& v_) :
    i(i_), v(v_) {}
  ~Widget() {std::cout << "destructor called\n";}
  int i;
  std::vector<int> v;
};

int main() {
  auto wp(std::make_shared<Widget>(42,
    std::vector<int>{1, 2, 3}));
  assert(wp.use_count() == 1);
  assert(wp->i == 42 && wp->v.size() == 3);
  std::shared_ptr<std::vector<int>> vp(wp, &wp->v);
  assert(wp.use_count() == 2 && vp.use_count() == 2);
  assert(vp->size() == 3);
  wp = nullptr; // equivalently: wp.reset();
  // managed Widget object not destroyed
  assert(wp.use_count() == 1 && vp->size() == 3);
  vp = nullptr; // equivalently: vp.reset();
  // managed Widget object destroyed
  // ...
}
```
```