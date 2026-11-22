
To learn more about detailed implementation and the practical application of ObjectPool, explore the source code in the Demo3f project.

### Applying ObjectPool

In this demo, a character is present in the scene, and the player has a third-person view to observe it. Click the left mouse button to fire a bullet. Each bullet has a lifespan of 3 seconds and will be deactivated when this time expires.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_121_0.png)

Figure 3.7 - Firing pooled bullets

Demo3f defines a Bullet class that inherits from the PoolableObject class, allowing it to be managed by _pool, which is an instance of ObjectPool. Consequently, the _bulletPool variable is defined as a member of the Demo3f class in the Demo3f.h file:

```
ObjectPool<Bullet> _bulletPool;
```

Please refer to the following code implementation of the Bullet class for more details:

```
class Bullet : public PoolableObject
{
private:
    Vector3 _position;
    Vector3 _velocity;
    float _radius;

public:
    void SetPosition(Vector3 Position, Vector3 Velocity) {
        _position = Position;
        _velocity = Velocity;
    }
    void Update() {
        if (_isActive) {
            _lifespan -= ElapsedSeconds;
            _position.x += _velocity.x * ElapsedSeconds;
            _position.y += _velocity.y * ElapsedSeconds;
            _position.z += _velocity.z * ElapsedSeconds;
        }
    }
    void Draw() override {
        if (_isActive) {
            DrawSphere(_position, _radius, RED);
        }
    }
    void Activate() override {
        super::Activate();
        _lifespan = BULLET_LIFETIME;
    }
}
```

Congratulations on completing Chapter 3! You've now gained insights into some valuable algorithms and learned how to apply them in your game development practice. We hope you're excited to put these new techniques into action and that they add a new layer of creativity and efficiency to your work. Enjoy the journey and have fun as you bring your game development projects to life!

### Summary

This chapter explored several key algorithms and techniques fundamental to game development, starting with randomization. It introduced the concept of generating random numbers in C++. Randomization forms the basis of many game mechanics, ensuring that experiences remain fresh and dynamic with each playthrough.

Building on this, the chapter moved on to selection algorithms. It covered random selection, which is useful for picking elements from a dataset. Weighted random selection was also discussed, allowing developers to assign different probabilities to various outcomes, which is ideal for games where certain items or events are rarer than others. Additionally, exclusive selection, which ensures no repetitions, was explored as spawning characters. These concepts were brought to life through C++ code examples in Demo3a and Demo3b, showcasing practical implementations.

Shuffling was introduced next, with a detailed explanation of the Fisher-Yates shuffle algorithm. This technique was demonstrated by shuffling a deck of cards. Demo3c showed the step-by-step process of how the Fisher-Yates algorithm is applied in C++ to randomize the order of cards in a deck.

Following shuffling, some C++ STL sorting functions were introduced. The `quick_sort` function was used in Demo3d, demonstrating how to efficiently arrange cards in a hand, ensuring they are sorted in proper order.

The chapter then shifted focus to procedural generation, a powerful method for dynamically creating game content. In this section, the random acrylic maze generator algorithm was used to build a maze with one entrance and one exit, providing a hands-on example of procedural generation in action. Demo3e illustrated the step-by-step process of generating the maze.

Finally, the chapter concluded with a discussion on object pooling, a technique for managing memory efficiently by reusing a fixed pool of objects rather than creating and destroying them repeatedly. This section demonstrated how object pooling is applied to manage a limited number of bullets in a game. By employing an exponential growth strategy, the object pool expands as needed.

In the next chapter, the focus shifts to techniques for displaying 2D graphics and creating visual effects, setting the stage for the visual aspects of game development.

## Part 2

### Graphics Algorithms in Practice

In this part, the focus shifts to the visual foundation of game development: graphics rendering. Whether you're building a classic 2D side-scroller or a fully immersive 3D world, understanding how to render and control visual elements is essential to delivering a compelling gameplay experience.

You'll begin by exploring 2D graphics rendering, learning how to efficiently load and manipulate images, apply blending techniques, and create visual effects like parallax scrolling and isometric projection. From there, the journey continues into camera systems, which are critical to how players view and interact with the game world. You'll gain hands-on experience building a variety of camera types, including third-person, rail, and split-screen views.

Next, you'll dive into the world of modern 3D graphics, covering topics such as shader programming, lighting, and rendering pipelines from a GPU perspective. As you progress, you'll learn how to enhance the realism and performance of your scenes through advanced rendering strategies and custom shaders.

Finally, you'll bring all these elements together by constructing a complete 3D game world—featuring terrain, skyboxes, animated characters, particle effects, and more—rendered efficiently and convincingly.

This part includes the following chapters:

- Chapter 4, 2D Rendering and Effects
- Chapter 5, The Camera and Camera Controls
- Chapter 6, 3D Graphics Rendering
- Chapter 7, Rendering a 3D Game World

## 4

### 2D Rendering and Effects

In this chapter, we will delve into the core principles and practical techniques of 2D graphics rendering, gaining insights into how modern GPUs handle 2D operations. While often overshadowed by 3D engines, 2D visuals remain essential for many gaming scenarios—whether it’s a standalone side-scroller or the user interface of a fully 3D title. You’ll learn how to load and manage images efficiently, apply color and alpha blending for striking visual effects, and integrate practical features like N-patch textures to build flexible, resizable UI elements.

Moving beyond simple sprite drawing, the chapter also covers parallax scrolling, a popular method for creating depth in side-scrolling backgrounds, and isometric projections, which let you convey a pseudo-3D feel on a 2D grid. Through a dedicated sample project, you’ll discover how to animate sprites, combine multiple layers for immersive scenes, and smoothly transition between images using additive or subtractive blending modes. In this chapter, you will learn about:

- Understanding 2D graphics operations behind the scenes
- Working with 2D texture rendering
- Using screen scrolling
- Rendering isometric maps

By the end of the chapter, you’ll have a robust toolkit for 2D game development: from displaying sprites and orchestrating beautiful particle-like effects to creating entire isometric worlds and intuitive, high-quality user interfaces. This foundation will ensure your 2D or hybrid 2D/3D projects are both visually appealing and efficiently rendered.

### Technical requirements

Download and open the project via the GitHub URL to open the example project demonstrated in this chapter: https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main

The following projects in the Knight Visual Studio solution (https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight) are used as samples for this chapter:

| Project Name | Description |
| :--- | :--- |
| Demo4texops | This project contains multiple demo code snippets for various texture drawing features in Knight. Use the enter key or left mouse button to go through them. |
| Demo4ss | This project demonstrates parallax side scrolling for a multi-layered background. |
| Demo4iso | This project demonstrates how to render an isometric map. |

Table 4.1 – Sample 2D graphics projects for this chapter

### Understanding 2D graphics operations behind the scenes

In this section, before we start writing a line of code to work with a 2D graphic image, let's first find out how the modern generation of GPU hardware and display drivers handle graphics images behind the scenes.

### Loading and rendering a texture as an image

The GPU hardware renders and processes graphic image data in real time. Real-time rendering is now predominantly managed by the modern generation of GPUs. As a result, understanding key concepts related to graphics hardware is crucial for developing games with smooth visuals and good runtime performance.
