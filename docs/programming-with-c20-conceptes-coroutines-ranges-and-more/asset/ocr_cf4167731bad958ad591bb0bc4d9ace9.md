I omitted the template-head to make it more readable. You can read it like a function declaration with a trailing return type. Or you can see the first part as the constructor of a class, which tells with the arrow how to instantiate that class, given that the constructor is called with the set of parameters in that order.

However, the fact that we need to write this explicit deduction guide is a difference from classes. Let's try out an exercise. Say instead of using an aggregate, we use a class with private members, and we provide a constructor. For the sake of completeness, we then also provide the now necessary access functions:

```
template<typename T>
struct ReturnCode {
  ReturnCode(T t, int e)
    : returnCode(t)
    , err(e)
  {}

  auto GetReturnCode() const { return returnCode; }
  int GetErrno() const { return err; }

private:
  T returnCode;
  int err;
};

auto Open(std::string_view fileName)
{
  // Works without specifying a type
  return ReturnCode(open(fileName.data()), errno);
}
```

The compiler's reward for all our effort is that it now generates an implicit deduction guide for the version of ReturnCode modeled as a class. You cannot say all that effort was without a reward! But you can say that it is insane that we have to change the entire design just to get support from the compiler now for free. Well,