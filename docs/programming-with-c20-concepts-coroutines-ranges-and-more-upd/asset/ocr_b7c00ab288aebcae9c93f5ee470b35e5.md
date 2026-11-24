```
bool Send(std::span<const char> data);
void Read(std::span<char> data);

void Use()
{
    std::array<char, 1'024> buffer{};
    Read(buffer);
    Send(buffer);

    // some code in-between

    char buffer2[2'048]{};
    Read(buffer2);
    Send(buffer2);
}
```

We can see that in this version, we substituted std::span into the function signature of Read and Send. The template-head is also gone. In Use, we can see that a span is constructible from a std::array as well as from a char array.

A std::span provides a member data to access its data and size to obtain the size of the data. We can ask an object of type span whether the object is empty, access the first (front) or last (back) element, and can access elements via the subscript-operator. std::span very much looks and feels like any other container of the STL, yet std::span is different. A std::span is, like a std::string_view (Std-Box 3.1 on page 117), only a view on the data. And this has nothing in common with std::ranges::view. A std::span stores only one pointer to the data and the length of the data. That implies that the data the std::span refers to must live longer than the span itself. Otherwise, we have UB because the memory the span points to is no longer valid. It is very important to notice that std::span is a non-owning container!

Below we see how a std::span looks internally:

```
template<typename T>
class Span {
```