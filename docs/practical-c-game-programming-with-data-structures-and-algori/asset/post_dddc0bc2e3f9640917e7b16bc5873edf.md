
Let’s create our own QuadTreeTerrainModelComponent, just like we did for HMapTerrainModelComponent in the previous example. The code is organized into three parts in QuadTreeTerrainModelComponent.cpp. The first part is easy: loading the grayscale image and converting it to the height map:

```
bool LoadHeightMapFromImage(const char* fileName)
{
    //file name checking ...
    Image image = LoadImage(fileName);
    // Store actual dimensions from the loaded image
    HeightMapWidth = image.width;
    HeightMapDepth = image.height;
    heightmap.resize(HeightMapWidth * HeightMapDepth);
    for (int z = 0; z < HeightMapDepth; ++z) {
        for (int x = 0; x < HeightMapWidth; ++x) {
            Color pixelColor = GetImageColor(image, x, z);
            heightmap[z * HeightMapWidth + x] = (float)pixelColor.r / 255.0f;
        }
    }
    UnloadImage(image); // Free image data from RAM
    return true;
}
```

Like the previous example, the main difference here is that the height map is stored as a normalized float value ranging from 0.0 to 1.0. This representation ensures that the height data is both compact and easily scalable, making it more efficient for terrain rendering calculations.

The most significant difference from the previous example is that we no longer create a model with fixed vertices and triangles. Instead, the triangles to be rendered are dynamically selected by each frame. This means that the set of triangles may vary from frame to frame, depending on the traversal results of the quadtree that we will build in the next steps. This approach allows for more adaptive and efficient rendering, especially in large, complex terrains.

## Building a quadtree for the terrain

The second part of QuadTreeTerrainModelComponent.cpp is focused on building the quadtree data structure for the height map terrain we just created. First is the class definition in QuadTreeTerrainModelComponent.h:

```
struct QuadTreeNode {
    BoundingBox bounds;
    QuadTreeNode* children[4];
    Vector2 center;
    float size;
    int depth; // Depth in the tree (0 = root)
    bool isLeaf; // Is this node a leaf?
    QuadTreeNode(BoundingBox b, int d) : bounds(b), depth(d), isLeaf(true)
    {
        for (int i = 0; i < 4; ++i) children[i] = nullptr;
        // Calculate center and size from bounds
        center.x=bounds.min.x+(bounds.max.x-bounds.min.x)/2.0f;
        center.y=bounds.min.y+(bounds.max.y-bounds.min.y)/2.0f;
        size = bounds.max.x - bounds.min.x;
    }
    // Recursive destructor
    ~QuadTreeNode() {
        for (int i = 0; i < 4; ++i) {
            delete children[i]; // recursively delete children
            children[i] = nullptr;
        }
    }
};
```

In the above class definition, each node records its own depth and a bool isLeaf for quickly identifying a leaf node. Let's take a look at how we build the quadtree:

```
void BuildQuadtreeNode(QuadTreeNode* node)
{
    // Stop subdividing if max depth is reached
    if (node->depth >= MaxQuadTreeDepth) {
        node->isLeaf = true;
        return;
    }
    // Calculate the size of potential children
    float halfSize = node->size / 2.0f;
    // Stop subdividing if the node's area is very small
    if (halfSize < terrainScale.x || halfSize < terrainScale.z)
    {
        node->isLeaf = true;
        return;
    }
    //If we are here, the node is not a leaf yet and can be subdivided
    node->isLeaf = false;
    // Get parent bounds
    Vector3 min = node->bounds.min;
    Vector3 max = node->bounds.max; // Y component of max is max terrain height
    // Define bounds for the four children
    // Child 0: Top-Left (NW)
    BoundingBox childBounds0 = { {min.x, min.y, min.z}, {min.x + halfSize, max.y, min.z + halfSize} };
    // Child 1: Top-Right (NE)
    BoundingBox childBounds1 = { {min.x + halfSize, min.y, min.z}, {max.x, max.y, min.z + halfSize} };
    // Child 2: Bottom-Left (SW)
    BoundingBox childBounds2 = { {min.x, min.y, min.z + halfSize}, {min.x + halfSize, max.y, max.z} };
    // Child 3: Bottom-Right (SE)
    BoundingBox childBounds3 = { {min.x + halfSize, min.y, min.z + halfSize}, {max.x, max.y, max.z} };
    node->children[0] = new QuadTreeNode(childBounds0, node->depth + 1);
    node->children[1] = new QuadTreeNode(childBounds1, node->depth + 1);
    node->children[2] = new QuadTreeNode(childBounds2, node->depth + 1);
    node->children[3] = new QuadTreeNode(childBounds3, node->depth + 1);
    // Recursively build children
    for (int i = 0; i < 4; ++i) {
        BuildQuadtreeNode(node->children[i]);
    }
}
```

The most crucial part of the above code is determining whether the current node is a leaf node (reaching the maximum depth) and correctly calculating each child's bounding box. It is important to note that the quadtree is built only once during the terrain initialization process, not in every frame. Once the quadtree structure is established, it remains static, and we can proceed to render the terrain efficiently.

## Traversing the quadtree for terrain rendering

The third part is rendering a quadtree terrain. The Draw() function of QuadTreeTerrainModelComponent is the starting point:

```
void QuadTreeTerrainModelComponent::Draw()
{
    __super::Draw(); // Call base class draw
    FrustumPlane frustumPlanes[6]; // Array to hold the frustum planes
    NumTriangles = 0;
    SceneActor->GetMainCamera()->ExtractFrustumPlanes(frustumPlanes);
    DrawQuadtreeNode(rootNode, SceneActor->GetMainCamera(), DebugShowBounds, frustumPlanes);
}
```

One important part is we retrieve the frustum of the current main camera by calling Knight's function SceneCamera::ExtractFrustumPlanes(). We then pass this camera frustum data into the recursive function DrawQuadtreeNode():

```
void DrawQuadtreeNode(QuadTreeNode* node, SceneCamera *pCamera, bool drawBounds, const FrustumPlane frustumPlanes[6])
{
    if (!node) return;
    if (!pCamera->IsBoundingBoxInFrustum(node->bounds, frustumPlanes)) {
    return; // Node is outside the frustum, so skip
    }
}
```

The above code calls Knight's SceneCamera::IsBoundingBoxInFrustum() function to determine if the bounding box of the current node is visible from the camera. Let's go back to Figure 7.12. Remember we mentioned node I is completely falling outside the frustum (light blue region) of the main camera and can be excluded from rendering? This SceneCamera function tests if the bounding box of the current node is visible. If it's completely invisible, we simply skip rendering it.

The next part of the code is also essential as it calculates the distance between the main camera and the current node. This distance is used to determine whether the current node’s depth matches the required LOD. If the depth is not sufficient, the function recursively calls itself with the four possible child nodes. If the depth is appropriate, it directly calls DrawTerrainChunk(), which performs the actual rendering task:

```
Camera3D camera=*pCamera->GetCamera3D(); //get the camera
float dx = camera.position.x - node->center.x;
float dz = camera.position.z - node->center.y; // node->center.y stores the Z-coordinate of the node's center
float distanceToNode = sqrtf(dx * dx + dz * dz);
//LOD Threshold: if distance is greater than node_size * factor, or if it's a leaf, or max depth draw it.
//Otherwise, recurse into children.
float lodThreshold = node->size * LevelOfDetailDistance;
if (node->isLeaf || distanceToNode > lodThreshold || node->depth >= MaxQuadTreeDepth - 1) { // -1 to ensure Leaves at max depth are drawn
    DrawTerrainChunk(node);
    // Optionally draw the bounding box for debugging ...
} else {
    //Recursively draw children
    for (int i = 0; i < 4; ++i) {
        if (node->children[i]) { // Check if child exists
            DrawQuadtreeNode(node->children[i], pCamera, drawBounds, frustumPlanes);
        }
    }
    // Optionally draw bounds of the parent node ...
}
```

Finally, the below code snippet pushes triangles into the GPU to render a single node:

```
void DrawTerrainChunk(QuadTreeNode* node)
{
//Some check ...
//Calculate the dimensions of the terrain in world space
float worldTotalwidth = HeightMapWidth * terrainScale.x;
float worldTotalDepth = HeightMapDepth * terrainScale.z;
}
```
