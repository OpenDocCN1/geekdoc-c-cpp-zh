We learned that we do not need more code in §8.4 on page 241 thanks to CTAD. The compiler determines how to instantiate a fixed_string object.

Now, we have our baseline. Let's see the new part and pass fixed_string as NTTP to a template. We use a class template called FixStringContainer, which takes a fixed_string and contains a method print. Guess what? This method prints out the contents of the string. Here it is:

```
```cpp
template<fixed_string Str> ① Here we have a NTTP
struct FixStringContainer {
    void print()
    {
        std::cout << Str.data << '\n'; ⑤ Use Str
    }
};

void Use()
{
    // ⑥ We can instantiate the template with a string
    FixedStringContainer<"Hello, C++"> fc{};
    fc.print(); ③ For those who believe it only if they see it
}
```
```

In ④, we see an NTTP. And for the first time, this NTTP is a class. We can use Str, the NTTP, inside FixStringContainer like any other NTTP. Str feels like a variable that is present inside FixStringContainer.

We create an object of type FixStringContainer straight forward, as shown in ⑤. Seeing a string between the angle brackets is probably unfamiliar. Finally, in ⑥, the print function is invoked, printing the string. Now, this shows an interesting mixture of compile-time and run-time. While the NTTP Str is supplied at compile-time, the template we access the contents later at run-time with print.

Before we move to a real-world example for good use of fixed_string, I first like to talk briefly about compile-time data.

# ## 9.3.2 What compile-time data do we have

I often get the question of why things should be made constexpr. The questions come from people who know and have understood the basics of constexpr. They