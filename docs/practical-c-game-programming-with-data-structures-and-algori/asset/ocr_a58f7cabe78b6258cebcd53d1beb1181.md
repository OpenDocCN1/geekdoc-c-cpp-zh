In each frame, after the Update() function is called on all SceneObject, the actual rendering tasks begin with BeginDrawing() and end with EndDrawing(). The code within these two functions performs the core rendering tasks.

Knight first calls the DrawOffscreen() virtual function. This function is intended for any pre-rendering setup and tasks before the _Scene is rendered to the screen framebuffer. You can override this function to ensure it runs before DrawFrame() is called. We'll make use of this in the next section.

After DrawOffscreen() is called, Knight tries to retrieve the main camera within the _Scene object. In previous examples, we created a camera like this:

```
_Scene->CreateSceneObject<PerspectiveCamera>("Camera")
```

This line not only creates the camera but also designates it as the "main camera" inside the _Scene object. Once a camera is retrieved from _Scene, Knight follows the default single-camera setup and renders the game scene in DrawFrame(). This is the typical execution path in our previous examples with 3D objects, where BeginMode3D() and EndMode3D() are handled automatically.

However, if we don't add a camera to the _Scene object, Knight assumes we want to handle all rendering operations manually, so it calls DrawFrame() directly without setting up the scene camera with BeginMode3D() and EndMode3D(). In this case, you'll need to manage all rendering tasks yourself.

This flexibility is exactly what we need to support multiple-camera rendering. If Knight doesn't find a camera in _Scene, it leaves per-frame rendering entirely up to us. So, we'll create two cameras, but we won't add them to _Scene; instead, we'll manage their rendering ourselves. The Demo5MultiCams project demonstrates how to use Knight to support multiple camera rendering.

# Working with RenderTexture

Let's start by rendering multiple cameras without having their outputs overwrite each other.

Until now, we've rendered the camera's view directly on the entire display screen. As discussed at the start of Chapter 4, the screen essentially acts as a framebuffer that displays the rendered result.

Modern graphics hardware allows us to create additional off-screen framebuffers and render content into them instead of directly to the screen framebuffer. These off-screen buffers can later be used as textures.