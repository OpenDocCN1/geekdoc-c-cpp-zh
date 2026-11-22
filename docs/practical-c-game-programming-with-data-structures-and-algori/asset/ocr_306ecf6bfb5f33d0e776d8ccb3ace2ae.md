The Update() function is responsible for calculating all particles' new positions based on their velocity, applying gravity to the vertical velocity, and updating life by the deltaTime. Particles gradually fade out towards the end of their lifetime by calculating the alpha component of the particle color.

For particles reaching the duration limit of their lifetime, they are recycled here:

```
// Remove dead particles
particles.erase(remove_if(
    particles.begin(), particles.end(),
    [](const Particle& p){return p.life<=0;}),
    particles.end());
```

When some particles get removed, we might need to spawn some new ones:

```
// Emit new particles
EmitParticles(deltaTime);
}
```

In the preceding code snippet, some particles reach the end of their lifetime and get removed, but we will continue to emit new particles so the total number of particles will not reduce to zero.

# Multi-pass rendering effects

In Chapter 6, we learned how to use material for better realism of lighting results and techniques like normal mapping. Now, let's dive deeper and explore how to use shadow to achieve greater realism. However, we will need to learn a new rendering technique for rendering the same object multiple times but with different settings for each rendering pass. Shadow is one of the graphic effects that need to use multi-pass rendering.

# Rendering shadows

Shadows add depth, realism, and spatial awareness but are computationally expensive. A common approach is shadow mapping, which uses a depth texture to check if each point on a surface is lit or blocked by an object from the light source. This method requires understanding the relationships between light, shadow-casting objects, and shadow-receiving surfaces.

Unlike single-pass rendering, which produces the final image in one go for all our previous projects, casting real-time shadows generally demands multiple passes in each frame—one from the light's perspective to build a shadow map, then another from the camera's viewpoint. Such multi-pass rendering also underpins effects like bloom or motion blur.