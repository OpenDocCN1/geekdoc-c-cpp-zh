```
class Base2Child : public Base2 ();

template<typename T>
void process(const T& t)
{
  static_assert(is_base_of<Base2, T>::value, "Basel should be a base for T.");
}
int main()
{
  process(Base1());
  process(Base2Child());
  //process(Base2()); // Error
  //process(BaseChild()); // Error
  return 0;
}
```

Code snippet from StaticAssert\StaticAssert.cpp

If you try to call the process() function template with an instance of Base2 or Base2Child, the compiler will issue an error that looks as follows:

```
1>test.cpp(13) : error C2338: Basel should be a base for T.
1>        test.cpp(21) : see reference to function template
1>        instantiation 'void process<Base2>(const T &)' being compiled
1>        with
1>        [
1>        T=Base2
1>        ]
```

# DEBUGGING TECHNIQUES

Debugging a program can be incredibly frustrating. However, with a systematic approach it becomes significantly easier. Your first step in trying to debug a program should always be to reproduce the bug. Depending on whether or not you can reproduce the bug, your subsequent approach will differ. The next three sections explain how to reproduce bugs, how to debug reproducible bugs, and how to debug nonreproducible bugs. Additional sections explain details about debugging memory errors and debugging multithreaded programs.

# Reproducing Bugs

If you can reproduce the bug consistently, it will be much easier to determine the root cause. Finding the root cause of bugs that are not reproducible is difficult, if not impossible.

As a first step to reproduce the bug, run the program with exactly the same inputs as the run when the bug first appeared. Be sure to include all inputs, from the program's startup to the time of the bug's appearance. A common mistake is to attempt to reproduce the bug by performing only the triggering action. This technique may not reproduce the bug because the bug might be caused by an entire sequence of actions.