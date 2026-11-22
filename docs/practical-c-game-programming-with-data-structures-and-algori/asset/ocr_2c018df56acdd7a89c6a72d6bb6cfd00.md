```
bool success = heightMap->CreateFromFile(terrainDimension, Vector2( 4, 4 ), ".../resources/textures/heightmap.png", ".../resources/textures/terrain_map.png');
```

We set the terrain size as 32x32 and used a repeatable grass texture with a tile size of 4x4:

![](bbox=[0.135, 0.2, 0.865, 0.545])

Figure 7.9 - Improving texture quality by introducing tiling

A good exercise for you is to extend this to allow more than a single type of texture used for terrain tiling. You can have repeatable tiles of sand, river, grass textures, etc.

Since we made the terrain a standard Model, we can use the handy DrawModel function to render the terrain:

```
void IMapTerrainModelComponent::Draw()
{
 DrawModel(model, this->_SceneActor->Position,1.0f, tint);
}
```

This is the simplest way to create a bigger terrain with a single Model. In the next section, we will discuss various ways to build bigger terrain.