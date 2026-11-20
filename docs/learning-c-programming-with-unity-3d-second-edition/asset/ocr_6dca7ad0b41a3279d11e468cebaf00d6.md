The m variable that is an instance of the Members class is now a thing we can use in the function. When we use m, we can access its members.

```
28 | void Start()
29 | {
30 | Members m = new Members();
31 | m.
32 | }

void Members.FirstFunction()
34 | {
35 | }
```

Type "m." and a new pop-up will appear in Visual Studio showing a list of things that m can do. FirstFunction, as well as a few other items, is in the list. These other items were things that Object was able to do. Accessing the different functions within a class is a simple matter of using the dot operator.

```
void Start()
{
    Members m = new Members();
    m.FirstFunction();
}
```

Finish off the m. by adding FirstFunction(); Running the script when it's attached to a cube or something in the scene will produce the following Console output. Objects and its members have many uses; though, this might not be clear from this one example.

![](bbox=[0.285, 0.592, 0.715, 0.665])

# 6.2.1.2 Thinking Like a Programmer

A peek into a programmer's thinking process reveals a step-by-step process of evaluating a situation and finding a solution for each step. The plan begins with an overall goal but finding the small incremental steps to reach the goal are just as important.

Gathering data and then doing something with the data follows. Then logic takes the front seat in this case, as the programmer needs to not only investigate each function, he or she must use but also clean up the thinking process as he or she writes code.

Intuition and deduction are a huge part of programming. The programmer needs to guess what sort of functions he or she should be looking for. With each new development environment, the programmer needs to learn the software's application programming interface, the interface between you (the programmer) and the application you're working with, in this case, Unity 3D.

At this point, we have some basic tools to do something interesting with our game scene. However, to make a game, we're going to read input from the keyboard, mouse, and any other input device that the player might want to use. An appropriate place to start would be looking up the word "input" in the Solution Explorer in Visual Studio.