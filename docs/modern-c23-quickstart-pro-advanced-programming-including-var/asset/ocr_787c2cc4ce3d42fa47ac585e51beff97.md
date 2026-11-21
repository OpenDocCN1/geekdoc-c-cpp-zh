```
}
// Run the simulation loop
for (int iteration = 0; iteration < 100; ++iteration) {
  update_particles(particles);
}
return 0;
}
```

Here, the particles are stored contiguously in memory, but the position and velocity data are interleaved. When the CPU loads a particle into the cache, both position and velocity data are fetched, even though only the position data is updated frequently. This can lead to inefficient use of the cache.

# Optimizing for Cache Efficiency

Now, to improve cache performance, we can separate the position and velocity data into different arrays. This way, when we update the positions, the CPU only loads the position data into the cache. This