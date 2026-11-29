```
```cpp
if (current_mode == Assert_mode::terminate_)
std::terminate();
}
```
```

```
```cpp
template<>
void dynamic<false, Error>(bool, const string&)
// do nothing
{
}
```
```

```
```cpp
void dynamic(bool b, const string& s)
// default action
{
dynamic<true, Error>(b,s);
}
```
```

```
```cpp
void dynamic(bool b)
// default message
{
dynamic<true, Error>(b);
}
}
```
```

I chose the name Assert::dynamic (meaning “evaluate at run time”) to contrast with static_assert (meaning “evaluate at compile time”);