```
// Create and populate the struct
Student data;
data.name = "Adam";
data.age = 22;
data.grade = 4.2;

// Pass the address of the struct as the argument
pthread_create(&thread_id, NULL, print_number, &data);

pthread_join(thread_id, NULL);

return 0;
}
```

In this example, the `thread_args` struct holds two integers. The `print_numbers` function casts its argument to a `thread_args *` and then accesses the fields of the struct. In the `main` function, we create a `thread_args` variable, set its fields, and then pass its address to `pthread_create`.

# Caution with Local Variables

When passing parameters to a thread function, be careful if the parameters are local variables. If the function that calls `pthread_create` (such as `main` in the above examples) returns before the thread has a chance to use the parameters, those variables may go out of scope and their values may be lost. To avoid this, you can dynamically allocate memory for the parameters, or ensure that the function doesn't return until the thread is done, for example by calling `pthread_join`.

In conclusion, passing parameters to thread functions in C is a powerful technique that allows each thread to have its own unique data or to share data between threads. By understanding how to use this technique, you can write more flexible and powerful multithreaded programs.