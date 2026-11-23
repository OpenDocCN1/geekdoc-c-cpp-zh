```
void print(int num)
{
    cout << num << " ";
}

int main()
{
    vector<int> vec{ 0,1,2,3,4,5,6,7,8,9 };
    process(vec, print);
    cout << endl;

    int sum = 0;
    process(vec, [sum](int num){sum += num;});
    cout << "sum = " << sum << endl;
    return 0;
}
```

The output of this example is as follows:

```
0 1 2 3 4 5 6 7 8 9
sum = 45
```

Instead of using std::function to accept callback parameters, you can also write a function template as follows:

```
template <typename F>
void processTemplate(const vector<int>& vec, F f)
{
    for (auto& i : vec) {
        f(i);
    }
}
```

This function template can be used in the same way as the non-template process() function, that is, processTemplate() can accept both raw function pointers and lambda expressions.

# LAMBDA EXPRESSIONS

Lambda expressions allow you to write anonymous functions inline, removing the need to write a separate function or a function object. Lambda expressions can make code easier to read and understand.

# Syntax

Let's start with a very simple lambda expression. The following example defines a lambda expression that just writes a string to the console. A lambda expression starts with square brackets [], called the lambda introducer, followed by curly braces {}, which contain the body of the lambda expression. The lambda expression is assigned to the basicLambda auto-typed variable. The second line executes the lambda expression using normal function-call syntax.

```
auto basicLambda = []{ cout << "Hello from Lambda" << endl; };
basicLambda();
```