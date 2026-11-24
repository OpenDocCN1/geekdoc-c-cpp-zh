move-only types, in case we want to move the values of an existing array into a std::array, we can std::to_array as well.

Especially when dealing with C-style arrays, remembering std::to_array is worth it the next time you come across such a code fragment.

# 10.4 span: A view of continuous memory

For this section, we suppose that we are writing a part software that sends and reads data. It doesn't matter for this example whether the software is a network protocol with which we communicate. Common functions on a Linux host are read and write from C. They both come with a value length API, which often looks like this:

```
bool Send(const char* data, size_t size);
void Read(char* data, size_t size);

void Use()
{
    char buffer1['1'024]{};

    Read(buffer, sizeof(buffer));
    Send(buffer, sizeof(buffer));

    // some code in-between

    char buffer2['2'048]{};
    Read(buffer, sizeof(buffer2));
    Send(buffer, sizeof(buffer2));
}
```

At the top, we see the two functions Send and Read. As I said, their real implementation doesn't matter for this example. Below them, we see how they are used, with two different arrays of type char. Imagine there is some code between the two example calls to Read and Send. Pause a moment and ask yourself the question of whether this code contains a bug.