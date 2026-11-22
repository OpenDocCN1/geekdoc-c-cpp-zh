The scrolling calculation is done in the Update() function (in Demo4ss.cpp):

```
void Demo4ss::Update(float ElapsedSeconds)
{
    _super::Update(ElapsedSeconds);
    scrollingBack -= 0.1f;
    scrollingMid -= 0.5f;
    scrollingFore -= 1.2f;
    if (scrollingBack <= -background.width * 2)
        scrollingBack = 0;
    if (scrollingMid <= -midground.width * 2)
        scrollingMid = 0;
    if (scrollingFore <= -foreground.width * 2)
        scrollingFore = 0;
}
```

The code above aligns textures to the left while accounting for the texture being scaled to twice its size, which affects scrolling. Varying scrolling speeds create an illusion of depth by making distant objects appear to move more slowly.

This parallax scrolling effect adds depth and immersion, enhancing the visual appeal of 2D games. But how can we push a 2D game to look more like a 3D experience? Let's explore that in the next section.

# Rendering isometric maps

An isometric map is a type of 2D representation used in games and simulations to depict a 3D environment from a fixed, tilted perspective. Isometric maps create an illusion of depth without using real 3D rendering. The most common view in isometric projection is from a 30-degree angle, where objects and characters appear to have volume and depth, even though they exist on a 2D plane.

Our demo project Demo41so demonstrates isometric map rendering. Figure 4.15 shows the running of the demo. It randomly picks available tiles from the tile group texture (as shown in Figure 4.15) to assemble an isometric tile map at runtime.