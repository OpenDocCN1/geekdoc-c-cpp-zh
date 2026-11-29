# Chapter 19

```
public:
// ...
private:
static const int short_max = 15;
int sz;
// number of characters
char* ptr;
union {
int space;
// unused allocated space
char ch[short_max+1];
// leave space for terminating 0
};
void check(int n) const
// range check
{
if (n<0 || sz<=n)
throw std::out_of_range e("String::at(0)");
}
```