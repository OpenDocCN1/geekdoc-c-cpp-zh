```
void Work(int i)
{
    if(i > 4)
        return;
    g.run(
    []{
        // spawned a task
        printf("%d\n", i);
        Work(i + 1);
        Delay(1);
        printf("%d\n", i);
    });
}

int main()
{
    int i = 0;
    Work(i);
    g.wait(); // wait for tasks to complete
}
code snippet Chapter7/7-14.cpp
```

# PARALLELIZING PIPELINED APPLICATIONS

The software pipeline pattern mimics a common assembly line in a factory. During the manufacturing process, the object being made is passed from one station to the next, with each station being responsible for carrying out a specific task.

Figure 7-6 (a) shows a pipelined application. The complete pipeline reads a set of numbers from the file Test_data, calculates the square root of the numbers, and then stores the results in a second file, Root_data.

The pipeline consists of three phases, or steps, as shown in Figure 7-6 (b). In the first phase, GetLine reads a line of numbers from the input file. In the second step, SqRoot calculates the square root for all the numbers in the line. Finally, PutLine writes the results into an output file.

![](bbox=[0.15, 0.67, 0.8, 0.93])

FIGURE 7-6: The recursive construct