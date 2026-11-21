```
};
struct Velocity {
    double vx, vy, vz; // 24 bytes total
};
```

```
struct Particle {
    Position pos; // 24 bytes for position
    Velocity vel; // 24 bytes for velocity
    char id; // 1 byte
};
```

```
int main() {
    std::cout << "Size of Cache-Optimized Particle: " << sizeof(Particle)
    << " bytes" << std::endl;
    return 0;
}
```