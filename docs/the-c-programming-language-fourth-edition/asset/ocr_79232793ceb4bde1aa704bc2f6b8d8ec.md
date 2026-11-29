the vectors returned into a single one, pfind_all() became an example of a common and popular group of parallel algorithms:

ptg10564057

+   [1]
+   Create a number of tasks to be run.

+   [2]
+   Run the tasks in parallel.

+   [3]
+   Merge the results.

This is the basic idea that, when developed into a framework so that the details of concurrent execution have been completely hidden, is commonly referred to as map-reduce [Dean,2004].

The example can be run like this:

```
void find_all_cheap_red()
{
assert(goods.size()%grain==0);
auto vp = pfind_all(goods,
[](Record& r) { return r.price<200 && r.color==Color::red; }); for
(auto p : vp)
cout << "record "<<*p << '\n';
}
```