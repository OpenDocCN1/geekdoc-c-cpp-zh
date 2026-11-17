![](bbox=[0.08, 0.1, 0.5, 0.34])

Progressive figures trace code segments to help students visualize the program flow. Color is used consistently to make variables and other elements easily recognizable.

Self-check exercises at the end of each section are designed to make students think through the new material—and can spark discussion in lecture.

+   SIDE TRACKER
+   11. Write a for loop that prints the odd numbers between 1 and 20 (inclusive).
+   12. How many numbers does this loop print?
+   for (int k = 10; k > 0; k--)
+   {
+       cout << k << endl;
+   }
+   13. Write a for loop that prints all even numbers between 12 and 20 (inclusive).
+   14. Write a for loop that computes the sum of the integers from 1 to n.
+   int sum = 0;
+   for (int i = 1; i <= n; i++)
+   {
+       sum += i;
+   }
+   Practice It Now you can try the exercises at the end of the chapter: R4.2, R4.7, P4.12.

![](bbox=[0.52, 0.22, 0.88, 0.5])

Optional engineering exercises engage students with applications from technical fields.

Engineering PP 7.20 Write a program that simulates the controlled movement of a "model train" system, set on a track that trains move in two concentric circles. The inner track has 10 segments, numbered 1 to 10 in clockwise order. The outer track has 12 segments, numbered 1 to 12 in clockwise order. The two tracks are connected at two junctions, such that each divided into two segments. Trains move clockwise on both tracks. A train may move clockwise on either track, or if that segment is occupied, to the adjacent segment on the other track. Define a struct type. Each segment has a pointer to the next and previous segments.

![](bbox=[0.72, 0.61, 0.85, 0.72])

```
#include <iostream>
using namespace std;
int main()
{
    // Compute the volume of a cube.
    double volume; // The volume of the cube
    double side_length; // The side length of the cube
    double cube_volume(double side_length);
    double volume = side_length * side_length * side_length;
    cout << "Volume: " << volume << endl;
    return 0;
}
```

Program listings are carefully designed for easy reading, going well beyond simple color coding. Functions are set off by a subtle outline.

```
Program Run
4 cube with side length 2 has volume 8
4 cube with side length 10 has volume 1000
```