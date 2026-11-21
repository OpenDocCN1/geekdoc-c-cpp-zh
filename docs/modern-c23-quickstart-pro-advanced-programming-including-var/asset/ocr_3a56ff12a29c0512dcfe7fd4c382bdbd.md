```
std::cout << "Multiplication: " << operation(calc, 3, 4) << std::endl; //
Outputs: Multiplication: 12

return 0;

}
```

In the above sample script, we store member functions add and multiply from the Calculator class inside a We pass the object calc to the std::function when calling the member functions. This technique allows you to store and invoke member functions dynamically, further enhancing the flexibility of Whether you are working with lambdas, regular functions, functors, or member functions, std::function provides a unified interface for handling all types of callable objects.