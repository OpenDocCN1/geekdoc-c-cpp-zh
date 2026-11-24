```
const char * const *charPtr = &c;
```

The first use of const says the contents of the location the pointer references will not be changed. The second use says that the pointer itself will not be changed. Admittedly, this looks a little confusing, but it's worth noting at this point in the text.³

3. The keyword const is not used in every program example where it can be employed; only in selected examples. Until you are familiar with reading expressions such as previously shown, it can make understanding the examples more difficult.

# Pointers and Functions

Pointers and functions get along quite well together. That is, you can pass a pointer as an argument to a function in the normal fashion, and you can also have a function return a pointer as its result.

The first case cited previously, passing pointer arguments, is straightforward enough: The pointer is simply included in the list of arguments to the function in the normal fashion. So, to pass the pointer list_pointer from the previous program to a function called print_list (), you can write

```
print_list (list_pointer);
```

Inside the print_list () routine, the formal parameter must be declared to be a pointer to the appropriate type:

![](bbox=[0.12, 0.53, 0.4, 0.55])

```
void print_list (struct entry *pointer)
{
    ...
}
```

The formal parameter pointer can then be used in the same way as a normal pointer variable. One thing worth remembering when dealing with pointers that are sent to functions as arguments: The value of the pointer is copied into the formal parameter when the function is called. Therefore, any change made to the formal parameter by the function does not affect the pointer that was passed to the function. But here's the catch: Although the pointer cannot be changed by the function, the data elements that the pointer references can be changed! Program 10.8 helps clarify this point.

Program 10.8 Using Pointers and Functions

![](bbox=[0.12, 0.85, 0.4, 0.87])

```
// Program to illustrate using pointers and functions
```