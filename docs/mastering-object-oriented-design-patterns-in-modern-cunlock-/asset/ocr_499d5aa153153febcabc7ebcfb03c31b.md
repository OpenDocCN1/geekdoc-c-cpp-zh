polymorphism in derived classes. Advanced techniques such as policy-based design also allow behavior to be parameterized at compile time, enabling developers to extend functionality without altering existing code. An illustration using abstract classes is shown below:

```
class Renderer {
public:
    virtual void render() const = 0;
    virtual ~Renderer() = default;
};
```

```
class OpenGLRenderer : public Renderer {
public:
    void render() const override {
        // Rendering logic for OpenGL.
    }
};
```

```
class VulkanRenderer : public Renderer {
public:
    void render() const override {
        // Rendering logic for Vulkan.
    }
};
```

```
class Scene {
public:
    Scene(std::unique_ptr<Renderer> r) : renderer(std::move(r)) {}

    void draw() const {
        renderer->render();
    }

private:
    std::unique_ptr<Renderer> renderer;
};
```

In this example, the Scene class is immune to modifications when new rendering techniques are introduced because new renderers simply inherit from Renderer without modifying Scene's implementation.