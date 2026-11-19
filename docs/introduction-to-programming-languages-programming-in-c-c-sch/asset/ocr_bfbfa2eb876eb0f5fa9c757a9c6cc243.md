```
}
```

We can define an overloaded function:

```
void enqueue(double v) {
    if (rear < queue_size)
        buffer[rear++] = v;
    else
        if (compact())
            buffer[rear++] = v;
}
```

These two functions have exactly the same functionality, but they deal with different types of values. Overloading is widely used in defining the same functions for different types of data.

Overloaded functions require to have different parameter lists. It is unfortunate that different return types cannot be used for overloading. For example, in the Queue example, we defined the function:

```
int dequeue(void) // return and remove the 1st element from the queue
    if (front < rear)
        return buffer[front++];
    else (cout<< "Error: Queue empty"<<endl; return -1;
}
```

We cannot define the following overloaded function:

```
double dequeue(void) {
    if (front < rear)
        return buffer[front++];
    else (cout<< "Error: Queue empty"<<endl; return -1;
}
```

The compiler will throw an error, as this function has the same parameter as the int dequeue(void) function. Both Java and C++ have the same definition of overloading.

What is the benefit of defining overloaded functions? It is more convenient for the users to call the overloaded functions. Without function overloading feature, we would have to write two different functions such as enqueueInt(int v) and enqueueDouble(double v), and the caller must use the correct function name with the parameter types. With the overloading feature, the user can call the same function using different parameter types.

Overloading allows us to have multiple constructors. Recall that a constructor must have the same name as the class. Without overloading, we can have one constructor only. A destructor cannot be overloaded, because a destructor cannot have any parameters or a return value. Two destructors could not be differentiated by the compiler.

# 3.5.2 Operator overloading

An operator in C++ is a built-in function that is often defined using a symbol name and the mathematical style. For example, +, -, *, /, <, ++, >>, and <<. These operators are predefined for primitive types of data. For example, +, -, *, and / are defined for numerical types, such as int and double. It is very convenient that we can overload these operators to user-defined object types. For example: