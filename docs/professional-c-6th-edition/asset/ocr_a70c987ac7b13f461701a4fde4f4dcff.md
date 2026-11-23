```
int sum(int* values, int count)
{
    int total ( 0 );
    for ( int i ( 0 ); i < count; ++i ) ( total += values[i]; )
}
return total;
}
```

```
int main()
{
    int values[] { 1, 2, 3 };
    int total ( sum(values, sizeof(values) );
    printf("%d\n", total);
}
```

It calculates the sum of a set of values. For the values 1, 2, and 3, you expect the sum to be 6; however, when running the code on my machine, the result is -2 for a debug build and some different random number each time I execute a release build, e.g., 920865056, -321371431, and so on. What’s going on? Use a symbolic debugger and its step-by-step execution mode to pinpoint the root cause of the wrong result. Consult the documentation of your debugger to learn how to step through individual lines of your code.

Exercise 31-4: (advanced) Modify the start-time debug mode example from earlier in this chapter to use std::source_location, discussed in Chapter 14, to get rid of the old-style LOG() macro. This is trickier than it sounds. The problem is that Logger::log() is a variadic function template, so you cannot just add a named source_location parameter after the variadic parameter pack. One trick is to use a helper_class, for example Log. The constructor accepts a variadic parameter pack and a source_location and forwards the work to Logger::log(). The final part of the trick is the following deduction guide; see Chapter 12, “Writing Generic Code with Templates”:

```
template <typename... Ts>
Log(Ts&... ) -> Log<Ts...>;
```