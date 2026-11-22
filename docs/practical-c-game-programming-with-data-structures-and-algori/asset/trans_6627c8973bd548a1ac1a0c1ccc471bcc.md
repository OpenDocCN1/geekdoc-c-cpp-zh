

让我们来看第二个演示类 CompressTextureDemo（在 Demo4TexOps.cpp 中）。这次，我们加载了两个纹理。它们实际上是同一张图片，但一个是原始未压缩格式，另一个是压缩的 DXT3 格式。原始纹理大小为 3.03 MB，而压缩后的纹理减小到 896KB。在 Create() 函数中，我们加载这两个纹理：

```cpp
void CompressTextureDemo::Create()
{
    Image art_org = LoadImage(".../resources/textures/demoart.png");
    original = LoadTextureFromImage(art_org);
    UnloadImage(art_org);
    Image art_cmp = LoadImage(".../resources/textures/demoart.dds");
    compressed = LoadTextureFromImage(art_cmp);
    UnloadImage(art_cmp);
    isReady = true;
}
```

在上述代码片段中，Knight 将根据源文件的格式确定文件格式并创建纹理。在这个演示类中，我们将未压缩纹理和压缩纹理图像并排渲染，以便您可以在以下代码中进行可视化比较：

```cpp
void CompressTextureDemo::Draw2D()
{
    Vector2 position = { 0, (float)(SCREEN_HEIGHT - original.height)/ 2.0f };
    DrawTextureEx(original, position, 0, 0.5f, WHITE);
    position.x += original.width / 2+100;
    DrawTextureEx(compressed, position, 0, 0.5f, WHITE);
}
```

如图 4.4 所示，这两个纹理之间的可视差异不大：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_136_0.png)

图 4.4 - 原始和压缩纹理格式的并排可视质量比较

> **注意**
> 请记住，某些压缩纹理格式对宽度和高度有二次幂限制。例如，尺寸 512x1024 或 2048x64。

选择合适的压缩纹理格式取决于游戏或应用程序的具体需求，包括平台、内存限制和所需的可视质量。

至于压缩比，它们可能取决于算法和原始图像的内容，范围从 1/6 到 1/2。为了进行非常粗略的估算，我们可以假设平均压缩比为 1/3。这样我们就可以粗略估算所需的 GPU 内存数量。

许多视觉效果惊人的 AAA 游戏所需的图形数据远超典型显卡可用的内存。然而，它们会仔细管理每帧的内存使用量，确保所用数据量保持在普通玩家硬件的限制范围内。

除了在适当时选择压缩纹理格式外，我们还可以通过避免多次加载同一张纹理图像来减少图形内存使用量。下一节将演示缓存的概念——一种高速数据存储层，用于存储数据子集（通常是暂时性的），以便未来对该数据的请求可以比访问数据的主存储位置更快地得到服务。

## 使用缓存避免重复加载同一纹理

游戏屏幕通常使用数百个纹理，其中有许多重复项（例如森林中 50 棵相同的树）。如果没有管理，这些纹理可能会不必要地加载多次。纹理缓存是一个数据存储层，强制执行以下规则：

- 通过跟踪 VRAM 中已加载的纹理来防止重复
- 再次请求时提供现有纹理
- 仅在需要时加载新纹理
- 管理容量限制——无论是允许的最大纹理数量，还是可用 VRAM 大小。

当纹理缓存达到容量时，必须驱逐现有纹理以腾出空间给新纹理。最常见的驱逐策略称为最近最少使用（LRU），它会移除最长时间未被访问的纹理。

## 实现 LRU 纹理缓存

下一个示例项目 LRUTextureCacheDemo（位于 Demo4TexOps 的 LRUTextureCacheDemo.cpp 中）演示了如何实现 LRU 纹理缓存。以下代码定义了 LRUTextureCacheDemo.h 中的 TextureCache C++ 类：

```cpp
class TextureCache {
private:
    struct CacheEntry {
        Texture2D texture; //the actual loaded texture object
        list<string>::iterator lru_it; //the position iterator
    };
}
```

前面代码的第一部分定义了 CacheEntry 结构体中已加载纹理的数据条目。CacheEntry 存储在一种新的集合类型 unordered_map 中：

```cpp
unordered_map<string, CacheEntry> cache;
```

unordered_map 是基于哈希表的关联容器，用于存储具有唯一键的键值对形式数据，并根据关联键提供快速值检索。在这里，我们使用字符串（纹理的图像文件名）作为键，在缓存中存储 CacheEntry 类型数据。

与数组或列表相比，使用 unordered_map 的优势在于性能。在 unordered_map 中查找特定元素的时间复杂度为 O(1)。当缓存中存储了数百个纹理时，这优于数组和列表的 O(N)。

我们还需要定义一个纹理图像文件名列表，在变量 lru_list 中表示最近使用的纹理列表。列表的头元素是最近使用纹理的文件名，尾元素是最近最少使用的纹理文件名：

```cpp
list<string> lru_list; // Most recently used list
```

为简单起见，我们将限制 TextureCache 实现中可以存储的最大纹理数量。我们需要两个变量来跟踪允许的最大数量和当前加载的纹理数量：

```cpp
size_t max_size; //maximum number of textures allowed
size_t current_size = 0; //current number of textures
```

类的构造函数设置了此纹理缓存中可以存储的最大纹理数量：

```cpp
TextureCache(size_t size) : max_size(size) {}
```

最重要的是 GetTexture() 函数。该函数实现了缓存机制的核心逻辑：

```cpp
Texture2D* GetTexture(const std::string& filePath)
{
    auto it = cache.find(filePath);
    if (it != cache.end()) { //we find one!
        // Move to front of LRU list (most recently used)
        lru_list.erase(it->second.lru_it);
        lru_list.push_front(filePath);
        it->second.lru_it = lru_list.begin();
        NumHit++;
        return &it->second.texture;
    } else //nope, there is no such texture found
        NumMiss++;
}
```

前面的代码通过 NumHit（缓存命中——找到并返回纹理）和 NumMiss（缓存未命中——不存在这样的纹理）计数器来监控缓存性能。

该函数的其余部分使用 LoadTexture() 加载纹理，并检查是否仍有可用空间来存储纹理。如果达到允许的最大纹理数量，我们只需删除 lru_list 的最后一个元素，为新加载的纹理腾出空间：

```cpp
Texture2D texture = LoadTexture(filePath.c_str());
//...
if (current_size >= max_size && !lru_list.empty()) {
    string lru_key = lru_list.back(); //get the Last element
    UnloadTexture(cache[lru_key].texture); //unload texture
    cache.erase(lru_key); //remove data
    lru_list.pop_back(); //remove reference as well
    current_size--; //update current size
}
```

代码的最后一部分是将新添加的纹理加入缓存，并将其设为最近使用的纹理（lru_list 的头部）：

```cpp
lru_list.push_front(filePath);
cache[filePath] = { texture, lru_list.begin() };
current_size++;
return &cache[filePath].texture;
}
```

TextureCache() 类的演示用法在 LRUTextureCacheDemo.cpp 中实现。与其他演示一样，它重写了 Create() 和 Draw2D() 函数。与其他演示代码不同，我们在这里不预加载所需的纹理：

```cpp
void LRUTextureCacheDemo::Create()
{
    isReady = true;
}
```

相反，所有必需的纹理仅在需要时加载。textureCache 将管理新纹理的加载，并避免加载已存在的纹理：

```cpp
void LRUTextureCacheDemo::Draw2D()
{
    int index = ((int)GetTime()/2) % texturePaths.size();
}
```

前面的代码根据游戏应用程序启动以来的时间计算所需纹理的索引，并将文件名传递给 textureCache 的 GetTexture() 函数：

```cpp
Texture2D* texture=
    textureCache.GetTexture(texturePaths[index]);
```

如果没有缓存，Draw2D() 会每帧重新加载相同的纹理，迅速耗尽 VRAM。我们的纹理实现通过重用现有纹理来防止这种冗余加载。

代码的其余部分显示 lru_list 的内容，因此您可以了解该列表如何维护最近使用的纹理：

```cpp
// Draw the texture
DrawTexture(*texture, SCREEN_WIDTH / 2 - texture->width / 2, SCREEN_HEIGHT / 2 - texture->height / 2, WHITE);
// Draw cache info
DrawText(TextFormat("Cache Size: %d/%d Hit:%d, Miss:%d", textureCache.Size(), textureCache.MaxSize(), textureCache.NumHit, textureCache.NumMiss), 10, 30, 20, WHITE);
for (int i = 0; i < textureCache.Size(); i++) {
    DrawText(TextFormat("Texture:%s", textureCache.GetTexturePath(i).c_str()), 15, 75 + i * 30, 20, (i == index) ? GREEN : WHITE);
}
```

