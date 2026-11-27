3 Postconditions: strcmp(what(), what_arg.c_str()) == 0.

runtime_error(const char* what_arg);

4 Effects: Constructs an object of class runtime_error.

5 Postconditions: strcmp(what(), what_arg) == 0.

# 19.2.8 Class range_error [range.error]

```
namespace std {
class range_error : public runtime_error {
public:
explicit range_error(const string& what_arg);
explicit range_error(const char* what_arg);
};
};
```

1 The class range_error defines the type of objects thrown as exceptions to report range errors in internal computations.

range_error(const string& what_arg);

2 Effects: Constructs an object of class range_error.

3 Postconditions: strcmp(what(), what_arg.c_str()) == 0.

range_error(const char* what_arg);

4 Effects: Constructs an object of class range_error.

5 Postconditions: strcmp(what(), what_arg) == 0.

# 19.2.9 Class overflow_error [overflow.error]

```
namespace std {
class overflow_error : public runtime_error {
public:
explicit overflow_error(const string& what_arg);
explicit overflow_error(const char* what_arg);
};
};
```

1 The class overflow_error defines the type of objects thrown as exceptions to report an arithmetic overflow error.

overflow_error(const string& what_arg);

2 Effects: Constructs an object of class overflow_error.

3 Postconditions: strcmp(what(), what_arg.c_str()) == 0.

overflow_error(const char* what_arg);

4 Effects: Constructs an object of class overflow_error.

5 Postconditions: strcmp(what(), what_arg) == 0.

# 19.2.10 Class underflow_error [underflow.error]

```
namespace std {
class underflow_error : public runtime_error {
public:
explicit underflow_error(const string& what_arg);
};
};
```