```
float worldOriginX = -worldTotalwidth / 2.0f;
float worldOriginZ = -worldTotalDepth / 2.0f;
//Convert node's bounds to heightmap grid coordinates
int mapStartX = Clamp((int)roundf((node->bounds.min.x - worldOriginX) /
terrainScale.x), 0, HeightMapWidth - 1);
int mapStartZ = Clamp((int)roundf((node->bounds.min.z - worldOriginZ) /
terrainScale.z), 0, HeightMapDepth - 1);
int mapEndX = Clamp((int)roundf((node->bounds.max.x - worldOriginX) /
terrainScale.x), 0, HeightMapWidth + 1);
int mapEndZ = Clamp((int)roundf((node->bounds.max.z - worldOriginZ) /
terrainScale.z), 0, HeightMapDepth) + 1;
//Ensure there's at least one quad to draw
if (mapEndX < mapStartX || mapEndZ <= mapStartZ)
return;
//Step determines the resolution of this chunk.
int step = 2;
```

Unlike the previous Demo7HMAP example, we simply call raylib's DrawModel() to render a whole terrain mesh in the 3D model. In the following code, we will use raylib's immediate-mode low-level API to stream raw triangle data to the GPU. The reason we do so is because, each frame, we only pick a few subsets of nodes to render, so the triangle data is dynamically assembled frame by frame:

```
rlEnableTexture(terrainTexture.id); // Enable texturing
rlBegin(RL_TRIANGLES); // Start drawing triangles
rlColor4ub(255, 255, 255, 255); // Set vertex color to white to show
original texture colors
rlSetTexture(terrainTexture.id); // Bind the texture
for(int z = mapStartZ; z < mapEndZ - step; z += step)
{
for (int x = mapStartX; x < mapEndX - step; x += step){
//Get normalized height values for the four corners
float h1 = GetHeightmapValue(x, z); // Top-Left
float h2 = GetHeightmapValue(x + step, z); // Top-right
float h3 = GetHeightmapValue(x,z+step); //Bottom-Left
float h4 = GetHeightmapValue(x+step,z+step); // Bottom-right
// Calculate world coordinates for the four corners
Vector3 p1 = { worldOriginX + x * terrainScale.x ,
h1 *
terrainScale.y, worldOriginZ + z * terrainScale.z };
Vector3 p2 = { worldOriginX + (x + step) * terrainScale.x, h2 *
terrainScale.y, worldOriginZ + z * terrainScale.z };
```