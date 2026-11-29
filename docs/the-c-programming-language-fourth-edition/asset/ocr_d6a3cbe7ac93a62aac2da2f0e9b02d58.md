Default constructor: fl has not been used

call_once(fl,f,args)

Call f(args) if fl hasn't yet been used

For example:

```
class X {
public:
X();
// ...
private:
// ...
static once_flag static_flag;
static Y static_data_for_class_X;
static void init();
};
X::X()
{
call_once(static_flag,init());
}
```

One way to think about call_once() is as a way to simply modify preconcurrency code that relies on initialized static data.