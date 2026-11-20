# unordered_set With Base Hook

```
1 #include <iostream>
2 #include <vector>
3 #include <boost/intrusive/unordered_set.hpp>
4 
5 namespace bi = boost::intrusive;
6 
7 class Widget : public bi::unordered_set_base_hook<> {
8 public:
9 Widget(int value = 0) : value_(value) {}
10 int get_value() const {return value_;}
11 private:
12 int value_;
13 };
14 
15 bool operator==(const Widget& a, const Widget& b)
16 {return a.get_value() == b.get_value();}
17 
18 std::size_t hash_value(const Widget& a) {return std::size_t(a.get_value());}
19 
20 int main() {
21 std::vector<Widget> widgets;
22 for (int i = 0; i < 10; ++i) {widgets.push_back(Widget(i));}
23 using bucket_type = bi::unordered_set<Widget>::bucket_type;
24 using bucket_traits = bi::unordered_set<Widget>::bucket_traits;
25 bucket_type buckets[100];
26 bi::unordered_set<Widget> s(bucket_traits)(buckets, 100));
27 for (auto& w : widgets) {s.insert(w);}
28 for (auto& i : s) {std::cout << i.get_value() << ' \n';}
29 if (s.find(7) != s.end()) {std::cout << "found 7\n";}
30 return 0;
31 }
```