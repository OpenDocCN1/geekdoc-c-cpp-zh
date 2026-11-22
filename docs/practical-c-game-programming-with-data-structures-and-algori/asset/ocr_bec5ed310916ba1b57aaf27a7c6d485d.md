The next part of the code is also essential as it calculates the distance between the main camera and the current node. This distance is used to determine whether the current node’s depth matches the required LOD. If the depth is not sufficient, the function recursively calls itself with the four possible child nodes. If the depth is appropriate, it directly calls DrawTerrainChunk(), which performs the actual rendering task:

```
Camera3D camera=*pCamera->GetCamera3D(); //get the camera
float dx = camera.position.x - node->center.x;
float dz = camera.position.z - node->center.y; // node->center.y stores
the Z-coordinate of the node's center
float distanceToNode = sqrtf(dx * dx + dz * dz);
//LOD Threshold: if distance is greater than node_size * factor, or if
it's a leaf, or max depth draw it.
//Otherwise, recurse into children.
float lodThreshold = node->size * LevelOfDetailDistance;
if (node->isleaf || distanceToNode > lodThreshold || depth >=
MaxQuadTreeDepth - 1) { // -1 to ensure Leaves at max depth are drawn
DrawTerrainChunk(node);
// Optionally draw the bounding box for debugging ...
} else {
//Recursively draw children
for (int i = 0; i < 4; ++i) {
if (node->children[i]) { // Check if child exists
DrawQuadtreeNode(node->children[i], pCamera, drawBounds,
frustumPlanes);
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
```