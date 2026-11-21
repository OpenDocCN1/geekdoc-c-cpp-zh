```
```cpp
std::shared_ptr parentSystem; // Shared ownership of the
ParticleSystem

double x, y, z; // Position

Particle(const std::string& particle_id, double x, double y, double z)
: id(particle_id), x(x), y(y), z(z) {

std::cout << "Particle " << id << " created.\n";

}

~Particle() {

std::cout << "Particle " << id << " destroyed.\n";

}

void interact() {

if (auto ps = parentSystem.lock()) { // Use weak_ptr to safely access
the ParticleSystem

std::cout << "Particle " << id << " interacting with its parent
system.\n";

}
```
```