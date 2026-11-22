
![](img/175d555d71dc6eb73bedfa229b3f8dfe_255_0.png)

Figure 7.5 – The shadow edge is too sharp

The edges of the shadow currently appear too sharp, which can make them look unnatural. To enhance the visual quality, we can soften the shadow edges.

## Softening the shadow edges

A commonly used technique in real-time applications is Percentage-Closer Filtering (PCF) shadow mapping to soften the edges of shadows. This approach averages the shadow value of the current pixel with those of its neighboring pixels.

For this implementation, we average the surrounding 8 pixels along with the center pixel, resulting in a total of 9 pixels. The code needs to be refined using a double loop:

```glsl
vec2 texelSize = vec2(1.0f / float(shadowMapResolution));
for (int x = -1; x <= 1; x++)
for (int y = -1; y <= 1; y++) {
float sampleDepth = texture(shadowMap, sampleCoords + texelSize *
vec2(x, y)).r;
if (curDepth - bias > sampleDepth) shadowCounter++;
}
finalColor = mix(finalColor, vec4(0,0,0,1), float(shadowCounter) /
float(numSamples));
```

Here, we use the built-in mix() function to interpolate the final color to produce a smoothed shadow edge.

Now open ShadowMapRenderPass.cpp and replace the fragment program shadowmap-bias.fs with shadowmap-pcf.fs in line 17:

```cpp
shadowShader = LoadShader(".../resources/shaders/glsl330/shadowmap.vs",
".../resources/shaders/glsl330/shadowmap-pcf.fs");
```

Save the changes and run the project again, you can now see the edge of the shadow improves a lot – with the cost of sampling an additional 8 pixels and averaging them.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_256_0.png)

Figure 7.6 – Using the Percentage-Closer Filtering algorithm to soften the shadow

In the demo project Demo7PCFShadow, we also render a debug view of the depth texture on the right side of the screen. You can also use the I, J, K, and L keys to move the light source around and see the different shadow effects.

The PCF shadow mapping algorithm has some immediate benefits:

- Flexible: PCF works with various types of light sources (directional, point, and spotlights).
- Real-time performance: It's relatively fast and efficient, making it suitable for real-time applications like video games.

However, shadow mapping isn't flawless:

- Aliasing: Low-resolution maps or large shadowed areas can introduce jagged edges; techniques like PCF help soften them.
- Perspective artifacts: Objects near the camera but far from the light can show distortions due to non-uniform depth sampling. Cascaded Shadow Maps (CSMs) alleviate this by splitting the shadow map into segments for more precise detail.

Shadow mapping is widely used due to its flexibility and compatibility with various types of lights, though it has limitations like aliasing and precision issues that require additional techniques to mitigate. Despite these challenges, shadow mapping remains one of the most popular and practical shadow techniques in real-time 3D rendering.

Thus far, we have explored rendering techniques applicable to individual elements within the scene, like player characters, props, and buildings. Now, we will broaden our scope to learn the rendering techniques necessary for handling terrain.

## Creating a large outdoor landscape

In 3D game development, several common methods are used to create 3D landscapes. For relatively small terrains, the terrain can be modeled directly as a 3D object. The rendering of small terrain is no different than rendering other objects in the game. This section will focus on creating and rendering larger outdoor terrain.

Let's start with something simple: instead of manually constructing the 3D terrain model, a flat image can be used to generate uneven and rolling 3D terrain. This technique is known as height mapping.

## Height-mapping 3D terrain

A height-mapped 3D terrain uses a 2D grayscale image to set surface elevations: each pixel's brightness defines the height of a corresponding grid vertex, as shown in Figure 7.7:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_258_0.png)

Figure 7.7 - The height map uses the grayscale value to represent height

In Figure 7.7, lighter pixels represent higher elevations, darker ones lower. By scaling these values, you can adjust vertical exaggeration. This method is both efficient and popular for realistic terrain since it generates complex shapes from simple data structures.

The sample project Demo7HMap implements the height-mapped terrain.

The following code in HMapTerrainModelComponent.h makes the terrain a Component so we can reuse it later:

```cpp
class HMapTerrainModelComponent : public Component
{
public:
    HMapTerrainModelComponent();
    ~HMapTerrainModelComponent();
    bool CreateFromFile(Vector3 terrainDimension, Vector2 texTileSize, const char* pHeightmapFilePath, const char* pTerrainTexturePath);
    void Update(float ElapsedSeconds) override;
    void Draw() override;
    Image heightMapImage;
    Model model;
    Mesh mesh;
    Color tint = WHITE;
    friend SceneActor;
protected:
    Mesh GenMeshHeightmapEx(Image heightmap, Vector3 size, Vector2 texPatchSize);
};
```

The component is implemented in HMapTerrainModelComponent.cpp. The CreateFromFile() function loads the height map from the image file into the Image object heightMapImage. We will use this height map to create the actual 3D Mesh object to build our 3D terrain Model object.

In this project, we will build a terrain feature partially supported by raylib, so we will try to customize it to our needs but still make the best use of raylib. The first thing is to create the terrain. It's implemented in CreateFromFile() and here is a simplified version (with some error-checking code removed):

```cpp
bool HMapTerrainModelComponent::CreateFromFile(Vector3 terrainDimension,
Vector2 texFileSize, const char* pHeightmapFilePath, const char* pTerrainTexturePath)
{
    heightMapImage = LoadImage(pHeightmapFilePath);
    Texture2D texture = LoadTextureFromImage(heightMapImage);
    mesh = GenMeshHeightmapEx(heightMapImage, terrainDimension,
    texFileSize);
    model = LoadModelFromMesh(mesh);
    model.materials[0].maps[MATERIAL_MAP_DIFFUSE].texture =
    LoadTexture(pTerrainTexturePath);
    return true;
}
```

In the above snippet, the most important part of the code lies in our custom function, GenMeshHeightmapEx(). raylib already provides a convenient function, GenMeshHeightmap(), which we initially used for the first implementation of this project. However, there's a limitation: the texture coordinates generated by GenMeshHeightmap() are designed for a single large texture that covers the entire terrain.

This approach works fine for a quick height map terrain demo, but it introduces a significant drawback when scaling the terrain bigger. As the terrain size increases, the single texture becomes stretched and blurred, reducing visual quality, as shown in Figure 7.8:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_260_0.png)

Figure 7.8 - The terrain texture gets blurry if we scale the size of the terrain up

To address this limitation, a more flexible implementation was needed—one that provides control over texture tiling. To achieve this, we deliver our own implementation, GenMeshHeightmapEx(), which overcomes this limitation and offers finer control over texture mapping for larger terrains.

The key difference from the original function provided by raylib is the addition of a parameter to control the texture patch size for tiling. This allows for tiling repeatable textures on the terrain surface, rather than using a single large texture for the entire terrain. As a result, the texture quality is much less affected by changes to the terrain's scale.

Below is a highlight of the changes made to the original function in HMHeightmapModelComponent.cpp of the Demo7HeightMap project:

```cpp
Mesh HMHeightmapModelComponent::GenMeshHeightmapEx(Image heightmap,
Vector3 size, Vector2 texPatchSize)
{
#define GRAY_VALUE(c) (((float)(c.r + c.g + c.b)/3.0f)
```
