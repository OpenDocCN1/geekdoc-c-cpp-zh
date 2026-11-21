```
class Widget
{
public:
  Widget& operator=( const Widget& ); // ???
  // ...
private:
  T1 t1_;
  T2 t2_;
};
```

Assume that any T1 or T2 operation might throw. Without changing the structure of the class, is it possible to write a strongly exception-safe Widget::operator=( const Widget& )? Why or why not? Draw conclusions.

In short: Exception safety cannot be achieved in general without changing the structure of Widget. In Example 22-1, it's not possible to write a safe Widget::operator=() at all. We cannot guarantee the Widget object will even be in a consistent final state if an exception is thrown, because there's no way we can change the state of both of the t1_ and t2_ members atomically, or even reliably back out to a consistent (same or different) state if things go wrong partway through. Say our Widget::operator=() attempts to change t1_, then attempts to change t2_ (one or the other member has to be done first, it doesn't really matter which, in this case). The problem is twofold:

If the attempt to change t1_ throws, t1_ must be unchanged. That is, to make Widget::operator=() exception-safe relies fundamentally on the exception safety guarantees provided by T1, namely that T1::operator=()—or whatever mutating function we are using—either succeeds or does not change its target. This comes close to requiring the strong guarantee of T1::operator=(). The same reasoning applies to T2::operator=().

If the attempt to change t1_ succeeds, but the attempt to change t2_ throws, we've entered a "halfway" state and cannot, in general, roll back the change already made to t1_. For example, what if our attempt to reassign t1_'s original value, or any other reasonable value, also fails? Then the Widget object can't even guarantee recovery to a consistent state that maintains Widget's invariants.

Therefore, the way Widget is structured in Example 22-1, its operator=() cannot be made strongly exception-safe. (See the accompanying sidebar, "A Simpler But Still Difficult Widget," for a simpler example that has a subset of the above problems.)

Our goal is to write a Widget::operator=() that is strongly exception-safe, without making any assumptions about the exception safety of any T1 or T2 operation. Can it be done? Or is all lost?