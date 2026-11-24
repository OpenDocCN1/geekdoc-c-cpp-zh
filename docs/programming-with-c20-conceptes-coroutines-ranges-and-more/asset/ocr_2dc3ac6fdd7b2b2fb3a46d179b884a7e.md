To convert a bool into a std::string, I have a function called ConvertToBoolString. If you look at the function definition of ConvertToBoolString, or better, where this definition is located, you can spot that I put ConvertToBoolString into a namespace called details. Other people have different names. Sometimes I call that namespace helper. I once saw hands_off. They all aim to carry the same intent, saying, this is part of internal implementation, please don't use the symbols in here somewhere. Yes, sometimes I have something to hide.

However, this approach is very weak. First of all, nobody knows what details means. Within the entire project? Only within this header file? Do you want to tell me this is a detail of the implementation that only I know, but can I use the symbols in this namespace everywhere I want?

There are more interpretations for us humans. For the compiler, this namespace simply means that we need to write details:: to reach ConvertToBoolString. That's all. The code will get processed each time this header file is included, and will also be compiled if required. And of course, everyone who is able to type details:: before the function name is allowed to use ConvertToBoolString, as far as the compiler is concerned.

Looking at the code again, we can say that we failed badly without any better options. We cannot get the compiler to check and obey the meaning of whatever name we have chosen for that namespace.

But that is the past. Let's see how modules improve everything.

# 4.3.2 Now I can hide my secrets from you...

With C++20's modules, we can shape our API design in a much better, robust way. Have a look at the C++20 version below.

```
export module strcat;  Declare and export a module strcat

import <type_traits>;
import <string>;

// The namespace is gone
std::string ConvertToBoolString(bool b)
{
    return b ? std::string{"true"} : std::string{"false"};
}
```

![](bbox=[0.83, 0.67, 0.86, 0.88])