Just like in our previous sample project, the main program Demo6Light.cpp first loads the lighting shaders, then creates four light sources:

```
void Demo6Light::Start()
{
    //...
    ////load Light shaders
    shader = LoadShader(TextFormat("../resources/shaders/glsl1i/lighting.vs", GLSL_VERSION), TextFormat("../resources/shaders/glsl1i/lighting.fs", 330));
    //...
    ////create lights
    lights[0]=CreateLight(LIGHT_POINT, Vector3 { -2, 1, -2 }, Vector3Zero(), YELLOW, shader);
    lights[1]=CreateLight(LIGHT_POINT, Vector3 { 2, 1, 2 }, Vector3Zero(), RED, shader);
    lights[2]=CreateLight(LIGHT_POINT, Vector3 { -2, 1, 2 }, Vector3Zero(), GREEN, shader);
    lights[3]=CreateLight(LIGHT_POINT, Vector3 { 2, 1, -2 }, Vector3Zero(), BLUE, shader);
    //...
}
```

The raylib API CreateLight() initializes and returns the Light structure. In the Update() function, we will pass the current camera position to the shader:

```
float cameraPos[3] = {pMainCamera->GetPosition().x, pMainCamera->GetPosition().y,y,pMainCamera->GetPosition().z};
SetShaderValue(shader, shader.locs[SHADER_LOC_VECTOR_VIEW], cameraPos, SHADER_UNIFORM_VEC3);
```

The vertex program is very similar to our own lighting vertex program. The magic of calculating multiple light sources happened in the program. First, we need light and camera information from the main program:

```
// Input lighting values
uniform Light lights[MAX_LIGHTS];
uniform vec3 viewPos; //position of camera
struct Light {
    int enabled; //non-zero means enabled
```