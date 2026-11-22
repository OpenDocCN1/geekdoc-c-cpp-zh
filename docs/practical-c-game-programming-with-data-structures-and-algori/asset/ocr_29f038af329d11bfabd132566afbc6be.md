After the first rendering pass completes, we obtain a depth map that stores the “depth” values from the light’s perspective. Now it’s ready to proceed to the next rendering pass.

# Implementing the shadow rendering pass of shadow mapping

Once the depth rendering pass is complete, the second pass requires the offscreen depth buffer produced by the previous pass. This is handled in the overridden BeginScene() function of the second scene renderer pass class, ShadowMapRenderPass, implemented in ShadowMapRenderPass.cpp:

```
```cpp
void ShadowMapRenderPass::BeginScene(SceneCamera* pOverrideCamera)
{
    pLight->lightViewProj = MatrixMultiply(pLight->lightView, pLight->
lightProj);
    SetShaderValueMatrix(shadowShader, lightVPloc, pLight->lightViewProj);
    //Make shadow map referenced texture as 5th texture, the first four
    textures are commonly used by other effects
    int slot = 4;
    rlActivateTextureSlot(slot);
    rlEnableTexture(depthTextureId);
    rlSetUniform(shadowMapLoc, &slot, SHADER_UNIFORM_INT, 1);
    pScene->_CurrentRenderPass = this;
    pActiveCamera = pScene->GetMainCameraActor();
    if (pOverrideCamera == nullptr)
        pActiveCamera = pOverrideCamera;
    BuildRenderQueue(pScene->SceneRoot, &shadowShader);
}
```
```

In the preceding code snippet, we enable the depth texture in the 5th texture slot (value = 4). Since most graphics applications typically use the first four slots, assigning it to the fifth slot is generally safe.

This time, we perform rendering using the usual active main camera but with a new shadow mapping vertex program (in shadowmap.vs).

The vertex program is straightforward. It calculates the gl_Position and passes the following attributes to the fragment shader:

```
```glsl
out vec3 FragPosition; //world position of the vertex
out vec2 FragTexCoord; //texture uv coordinates
out vec4 FragColor; //vertex color (if any)
out vec3 FragNormal; //normal in world space
```
```