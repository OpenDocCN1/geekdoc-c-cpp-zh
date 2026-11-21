```
```cpp
particles.push_back(particle);

particle->parentSystem = shared_from_this(); // Set parent system
using weak_ptr

std::cout << "Particle " << particle->id << " added to ParticleSystem
" << system_id << "\n";
}
```
```

```
```cpp
void interact_particles() {

for (const auto& particle : particles) {

particle->interact();

}
}
```
```

```
```cpp
};

// SimulationManager manages all particle systems

struct SimulationManager {
```
```