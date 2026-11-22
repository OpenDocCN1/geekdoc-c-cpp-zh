
Each section introduces one or more algorithms with illustrative examples. To cover more content while conserving space, we have not provided all the source code in the text. For a better understanding of the algorithms and their actual C++ implementations, please refer to the source code and comments provided in the demo projects (see the Technical requirements section). Engaging in your own exercises with the code will also be highly beneficial for reinforcing your learning.

## Technical requirements

Download the Knight Visual Studio solution from GitHub. Here is the link to the repository:

https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms

The demo projects for this chapter are located within the Knight Visual Studio solution (https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight), specifically under these project names:

| Project Name | Description |
|---|---|
| Demo3a | Random and weighted-random selections |
| Demo3b | Exclusive random selection |
| Demo3c | Fisher-Yates shuffling cards |
| Demo3d | Sorting cards |
| Demo3e | Maze generation |
| Demo3f | Object pooling |

Table 3.1 – Sample projects used in this chapter

These projects demonstrate the implementation of the concepts covered in this chapter and are integral to understanding the practical application of the discussed algorithms.

## Exploring randomization

Randomization plays a crucial role in game development, significantly enhancing the player experience and ensuring the game's longevity. It is often used to create dynamic and replayable content, which keeps the game fresh and engaging each time it is played. By introducing elements of unpredictability, randomization enhances the challenge and excitement within a game, making it more thrilling and immersive. Additionally, it is used to simulate real-life systems and phenomena, adding a layer of realism and complexity that resonates with players. Overall, the effective use of randomization can transform a game, making it more enjoyable and captivating.

Generating a random number is the fundamental technique of randomization. Understanding how to generate a random number within a specific range is essential, as it forms the foundation for all other randomization algorithms in game development. This fundamental knowledge equips developers to effectively grasp and apply randomization techniques, enabling them to incorporate randomness into their games more effectively.

While essential, making your game both unpredictable and enjoyable for players is one of the biggest challenges in game development. In classic games like Prince of Persia (first released in 1989) and early “Space Arcade” games, such as Space Invaders (first released in 1978), the gameplay followed a pre-designed linear progression with a fixed storyboard. The number of enemies and their movements, paths, and speeds were all pre-planned and remained the same with each playthrough. This predictability allowed players to quickly learn the patterns, making it easier to beat the game, which often led to lower player retention.

A better approach would be to utilize randomized elements, such as the number of enemies, their movement speed, and their positions as they enter the scene. Introducing randomness in these aspects can help overcome predictability, enhancing the game experience and keeping players more engaged.

Let's begin by introducing the fundamental algorithm for generating a random number.

### Understanding the algorithm

A common and easy-to-understand random number generation algorithm is the Linear Congruential Generator (LCG) method. It generates a sequence of pseudo-random numbers using the recurrence relation (an equation that finds the subsequent number dependent upon the previous number) based on the following formula:

$R_{n+1} = (a * R_n + c) \% m$

where:

- $R_{n+1}$ is the generated random number.
- $R_n$ is the previously generated random number.
- $a, c, \text{and } m$ are constants.
- $R_0$ represents the initial number provided at the start.

The complexity of generating a random number is $O(1)$.

### Implementing the code in C++

The following code snippet illustrates how to implement the Random class to help gain a deeper understanding of the process of generating random numbers. The first part defines variables that are used to generate random numbers:

```
#pragma once
#include <ctime>
class Random {
private:
    const unsigned long _a = 1664525; // Multiplier
    const unsigned long _c = 1013904223; // Increment
    unsigned long long _m = 0xffffff;
    unsigned long _seed;
public:
    Random(long Seed = -1) :_seed(Seed) {
        if (Seed < 0) {
            _seed = (unsigned long)std::time(0);
        }
        else {
            _seed = Seed;
        }
    }

    /*Function: Next()
    Calculate the next random number within [0, m).
    Returns: The next random unsigned long number.
    */
    unsigned long Next() {
        _seed = (unsigned long)((_a * _seed + _c) % _m);
        return _seed;
    }
    /*Function: NextInt()
    Calculate the next random number within [Min, Max).
    Returns: The next random integer number.
    */
    unsigned int NextInt(unsigned int Min, unsigned int Max) {
        if (Min >= Max) {
            return Min;
        }
        return Min + Next() % (Max - Min);
    }
    /*Function: NextFloat()
    Calculate the next random float-point number within [0.0f, 1.0f].
    Returns: The next random float-point number.
    */
    float NextFloat() {
        return static_cast<float>(Next()) / _m;
    }
    /*Function: NextFloat()
    Calculate the next random float-point number within [Min, Max].
    Returns: The next random float-point number.
    */
    float NextFloat(float Min, float Max) {
        return Min + NextFloat() * (Max - Min);
    }
};
```

The key part of the above code snippet is the Next() function, which uses the value of _Seed and the formula to generate the next random number and store it back to _Seed.

The Random class contains three random number generation functions:

- NextInt(Min, Max) generates a random integer number within the specified range of [Min, Max].
- NextFloat() generates a random float-point number within the range of [0.0f, 1.0f].
- NextFloat(Min, Max) generates a random float-point number within the specified range of [Min, Max].

**Note**
Brackets, [ or ], are used to indicate an inclusive endpoint value.
Parentheses, ( or ), are used to indicate an exclusive endpoint value.

Now that you've learned how to generate random numbers, let's explore the first application of random number generation in the problem of selection.

## Selection algorithms

Selection algorithms are used to optimize various in-game processes and enhance player experience. For instance, these algorithms can be applied to efficiently select the best moves or actions in strategy games, helping AI opponents to make decisions that simulate human-like behavior. In pathfinding and navigation, selection algorithms are also employed to determine the shortest or most efficient route for a character or object to follow. Additionally, they are used in procedural content generation, where elements such as terrain, dungeons, or loot are dynamically created, requiring efficient selection from a pool of possible configurations.

Three selection algorithms will be introduced in this section: simple random selection, weighted random selection, and the more advanced concept of reservoir sampling.

### Random selection

Random selection enables the choice of one element from a list of candidates, adding unpredictability to the gameplay experience. One use case of random selection is spawning a character at a random location from several possible spawn points.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_96_0.png)

Figure 3.1 - Spawning the character at one of the spawn points with equal probabilities
