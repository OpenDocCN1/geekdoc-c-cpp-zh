```
void Start ()
{
    print (ImANumber() + ImANumber());
}
int ImANumber()
{
    return 3;
}
```

Most often when we want to reduce complexity within a single function, we need to separate our code into other smaller functions. Doing so makes our work less cluttered and easier to manage. Once the code has been separated into different smaller functions, they become individual commands that can contain their own complexity.

We’re going to reduce the number of lines required in the Update loop. To do this, we’ll write our own function with a return type Vector3. Reducing the number of lines of code you have to muddle through is sometimes the goal of clean code.

ImANumber() isn’t a variable, it’s a function. In other words, you will not be able to assign something to ImANumber() as in the following example:

```
ImANumber() = 7;
```

There are ways to do something similar to this. We’ll need to use the contents in parentheses to assign ImANumber() a value for it to return.

# 6.3.4 Arguments aka Args (Not Related to Pirates)

We’ve seen the use of arguments (also known as args) earlier when we initialized a “Vector3(x,y,z);” with three parameters. To start, we’ll write a function that’s very simple and takes one arg.

# 6.3.4.1 The Basic Example

```
void Start ()
{
    print (INeedANumber(1));
}
int INeedANumber(int number)
{
    return number;
}
```

We start with an int INeedANumber (int number) as our function. The contents of this function are filled with int number, indicating two things. First is the type that we expect to be in our function’s argument list as well as a name or an identifier for the int argument. The identifier number from the argument list exists throughout the scope of the function.

```
void Start ()
{
    int val = INeedANumber(3) + INeedANumber(7);
    print (val);
}
int INeedANumber(int number)
{
    return number;
}
```

In this second example, we use the INeedANumber() function as a number. It just so happens to be the same number we’re using in its argument list. When we print out val from this, we get 10 printed to the Console panel. However, this doesn’t have to be the case.