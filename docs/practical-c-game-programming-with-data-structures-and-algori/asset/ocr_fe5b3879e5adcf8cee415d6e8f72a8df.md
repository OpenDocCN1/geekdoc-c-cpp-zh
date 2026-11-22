```
billboard->size = { billboard->source.width / billboard->source.height,
1.0f };
billboard->origin = Vector2Scale(billboard->size, 0.5f);
billboard->blendingMode = BLEND_ADDITIVE;
billboard->renderQueue = Component::<RenderQueueType>::AlphaBlend;
imposters.push_back(imposter);
}
```

In the above example, we created an empty SceneActor called imposter first, and then we created and added a BillboardComponent to the SceneActor. Now it's part of the scene. The Scene class handles the update and rendering of all SceneActor automatically.

One important setting is the blending mode from the above code example. This is a good time to refresh the various blending modes we learned about in Chapter 4. For brighter and shinier effects, we use the additive blending mode. For other effects, such as raindrops or floating dust, we can use multiplicative blending.

Despite the heavy use of billboards in many 3D games, they're not without some drawbacks:

+   - **Lack of depth**: Since they are flat, billboards do not convey depth accurately from all angles, which can be noticeable when viewed closely or from the side.
+   - **Limited detail**: Billboards work best for distant objects or effects; up close, the illusion of 3D may break.
+   - **Overdraw**: Using many overlapping billboards (such as in dense particle effects) can lead to overdrawing, which can impact performance.

However, billboard rendering is still an effective technique and is widely used in 3D game scenes. One particularly popular use case of billboards is to render particle effects. We will explore the implementation in the next section.

# Rendering visual effects with particle systems

In many gameplay scenes, we render and manage large numbers of billboards to create effects such as explosions (assembled from multiple firelight quads), raindrops, or water splashes—often involving hundreds or thousands of small images. These effects typically rely on a particle system, a manager class that generates, animates, and recycles individual particles over time.