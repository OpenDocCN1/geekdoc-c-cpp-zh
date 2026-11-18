![](bbox=[0.25, 0.08, 0.47, 0.26])

# **Answer 101:** In the base class destructor, we call the function clear.

This function calls a pure virtual function, delete_data.

During destruction, the derived class gets deleted first. When the derived class goes, so does the definition of delete_data. Next, the base class destructor is called. In this case, our list class indirectly calls delete_data, which is pure virtual. Because there is no derived class, the runtime system causes the program to abort.

# **Avoidance 37:** Do not call pure virtual functions from a constructor or destructor of an abstract class.

# **Answer 102:** I expect the results to be:

```
First 1
First 1
First 1
Second 1
Second 2
Second 3
```

but the results are:

```
First 0
First 0
First 0
Second 0
Second 1
Second 2
```

The problem is the statement:

```
return (i++);
```

Now I knew that this added one to i and returned. The problem is that i++ is the value of i before the increment. So what the statement really does is:

+   1. Save the value of i.

+   2. Increment i.