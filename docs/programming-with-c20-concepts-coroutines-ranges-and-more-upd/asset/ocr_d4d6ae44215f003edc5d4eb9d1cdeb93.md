```
Type is neither copy nor movable
struct NonCopyableOrMoveable {
  NonCopyableOrMoveable() = default;
  NonCopyableOrMoveable(const NonCopyableOrMoveable&) = delete;
  NonCopyableOrMoveable(NonCopyableOrMoveable&&) = delete;
  operator=(const NonCopyableOrMoveable&) = delete;
  operator=(NonCopyableOrMoveable&&) = delete;
  ~NonCopyableOrMoveable() = default;
};

NonCopyableOrMoveable RVO()
{
  return {}; // This is where RVO happens
}

void Use()
{
  // The return-object is created directly at myValue
  auto myValue = RVO();
}
```

We have a struct NonCopyableOrMoveable 4 which, as the name indicates, is neither copyable nor movable because we deleted the required special members. Yet this code compiles fine. The reason is that the compiler performs an optimization. Instead of creating the return-object on the stack in the function RVO 6 it creates it at the place where the return-object is assigned 7. That way it saves us a potentially expensive assignment operation. Since C++17, this optimization is mandatory.

# Utilizing Return Value Optimization thanks to designated initializers

We can take advantage of designated initializers to get the benefits of RVO by creating an object in the return statement, as illustrated in 8.