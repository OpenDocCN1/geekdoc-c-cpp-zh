# # Program 55: Sheepish Programming

Farmer Brown, a sheep farmer, had a neighbor who could just look at a flock and tell how many sheep there were at a glance. He wondered how his friend could count so fast, so he asked him.

> > "Ian, how can you tell how many sheep you have so quickly?"

> > "Simple," Ian replied. "I just count the legs and divide by 4."

Farmer Brown was so impressed by this that he wrote a short C++ program to verify the Ian sheep-counting algorithm. It wouldn't work for large herds. Why?

```
```cpp
/**********************************************************************
 * sheep -- Count sheep by counting the
 *     number of legs and dividing by 4. *
 **********************************************************************/
#include <iostream>
/*
 * The number of legs in some different
 * size herds.
 */
const short int small_herd = 100;
const short int medium_herd = 1000;
const short int large_herd = 10000;
/**********************************************************************
 * report_sheep -- Given the number of legs,
 *     tell us how many sheep we have.
 **********************************************************************/
static void report_sheep(
    const short int legs    // Number of legs
)
{
    std::cout <<
        "The number of sheep is: " <<
        (legs/4) << std::endl;
}
int main() {
    report_sheep(small_herd*4); // Expect 100
```
```