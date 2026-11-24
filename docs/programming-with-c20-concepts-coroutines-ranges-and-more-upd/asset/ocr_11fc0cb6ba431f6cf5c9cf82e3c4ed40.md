# 10.4 span: A view of continuous memory

For this section, we suppose that we are writing a part software that sends and reads data. For this example, it doesn't matter whether the software is a network protocol with which we communicate. Common functions on a Linux host are read and write from C. They both come with a value length API, which often looks like this:

```
bool Send(const char* data, size_t size);
void Read(char* data, size_t size);

void Use()
{
    char buffer1['0244];
}
Read(buffer, sizeof(buffer));
Send(buffer, sizeof(buffer));

// some code in-between

char buffer2[2'048];

Read(buffer, sizeof(buffer2));
Send(buffer, sizeof(buffer2));
}
```

![](bbox=[0.825, 0.255, 0.855, 0.615])

At the top, we see the two functions Send and Read. As I said, their actual implementation doesn't matter for this example. Below them, we see how they are used, with two different arrays of type char. Imagine there is some code between the two example calls to Read and Send. Pause a moment and ask yourself the question of whether this code contains a bug.

The answer is yes. The code does contain a bug. In the second Read/Send pair, buffer is passed as the first argument and sizeof(buffer2) as the length. Size of buffer two. But buffer2's size is twice that of buffer. Yes, better names could avoid this bug, but we have no guarantee for that. I personally dislike the call to sizeof very much. We have more to read, write, and the code asks for inconsistencies. We can also say that such code is not C++, so let's make this example more C++ish by using std::array: