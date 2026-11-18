It is much better and simpler is to tell the task manager when you are doing a set of statements that can't be interrupted. In pthreads, this is done with a mutex lock:

```
pthread_mutex_lock(&buffer_mutex);
++count;
*in_ptr = ch;
++in_ptr;
pthread_mutex_unlock(&buffer_mutex);
```

# Answer 93: Member variables are initialized in declaration order.

In this case, the statements:

```
) : width(i_width),
        height(i_height),
        area(width*height)
```

are executed in declaration order: 1) area, 2) width, 3) height. This means that area is initialized with undefined values of width and height, and then width and height are initialized.

# Avoidance 35: Write constructors so that variables are initialized in the order in which they are declared. (If you don't do this, the compiler will do it for you and cause confusion.)

# Avoidance 36: Never use member variables to initialize other member variables.

# Answer 94: In K&R style functions, the parameter declarations come immediately before the first curly brace.

That means that the declaration:

```
int sum(i1, i2, i3)
{
```

declares three parameters of default (int) type. Anything after that is declared as a local variable.

In particular

```
int sum(i1, i2, i3)
{
    int i1;   /* Local variable, not parameter */
    int i2;   /* Local variable, not parameter */
    int i3;   /* Local variable, not parameter */
```

The result is instead of summing three parameters, the program adds three uninitialized local variables. No wonder we get a strange result.

# Answer 95: The problem is the statement: