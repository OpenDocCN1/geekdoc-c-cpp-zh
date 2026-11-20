# app/answer.cpp

```
```cpp
#include <iostream>
#include <hg2g/config.hpp>
#include <hg2g/answer.hpp>

int main() {
#ifdef HG2G_ZAPHOD
    std::cout << "HG2G_ZAPHOD is defined\n";
#endif
    std::cout << "According to version " << HG2G_VERSION <<
        " of the HG2G library:\n";
    std::cout <<
        "The answer to the ultimate question is " <<
        hg2g::answer_to_ultimate_question() << ".\n";
}
```
```