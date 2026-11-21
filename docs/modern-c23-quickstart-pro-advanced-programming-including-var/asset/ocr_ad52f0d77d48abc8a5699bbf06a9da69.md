technique is known as structure of arrays in contrast to the previous approach, which is called array of structures

Following is how we can implement the structure of arrays approach:

```
#include

#include

struct Position {
    double x, y, z;
};

struct Velocity {
    double vx, vy, vz;
};

void update_positions(std::vector& positions, const std::vector&
velocities) {
    for (size_t i = 0; i < positions.size(); ++i) {
        // Update position based on velocity
```