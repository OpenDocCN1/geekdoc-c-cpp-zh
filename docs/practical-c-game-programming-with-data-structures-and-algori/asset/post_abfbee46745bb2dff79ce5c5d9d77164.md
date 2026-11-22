
When a fragment shader is invoked, it operates in screen space or NDC space, depending on the context of the inputs it processes. The fragment program itself doesn't perform transformations but works with data passed from earlier pipeline stages.

In summary, the fragment shader typically receives interpolated world-space or view-space attributes and screen-space information such as the built-in variable gl_FragCoord. It uses these to compute the final color or other outputs for each pixel.

In graphics programming, the vertex program and the fragment program are essential stages in the GPU's rendering pipeline. These stages give you precise control over 3D rendering by defining how vertices are transformed and how pixels are colored.

In the next section, we'll dive into shader programming for writing vertex and fragment programs.

## Working with vertex and fragment programs

As the name suggests, vertex and fragment programs function much like standard C programs. They include an entry function, main(), to initiate the program, and allow you to declare local variables, functions, and even simple structures to handle complex data types.

Here is a minimal example of a vertex program, which translates 3D vertex data into 2D screen coordinates, preparing it for rendering on the screen:

```
#version 330
layout(location = 0) in vec3 vertexPosition;
layout(location = 1) in vec3 vertexColor;
out vec3 FragColor;
uniform mat4 mvp;
void main()
{
    gl_Position = mvp * vec4(vertexPosition, 1.0);
    FragColor = vertexColor;
}
```

Usually, we have both a vertex program and a fragment program, where the fragment program takes output from the vertex program and then prepares the final pixel for rendering on the screen.

The fragment program accompanied by the above vertex program is here:

```
#version 330
in vec3 FragColor;
out vec4 finalColor;
void main() {
    finalColor = vec4(FragColor, 1.0);
}
```

Before exploring what vertex and fragment programs do, we first need to load them into the graphics driver. These programs are then compiled and uploaded to the GPU, where they will be executed.

You can store vertex and fragment programs as simple C strings in your C/C++ source code. The following code snippet demonstrates how to compile and load these programs into the GPU:

```
// Load the vertex and fragment shaders
const char *vsCode = R"(The vertex program code above)";
const char *fsCode = R"(The fragment program code above)";
Shader shader = LoadShaderFromMemory(vsCode, fsCode);
```

Or you can put vertex program and fragment program code inside two text files and load the shader from the file:

```
Shader shader = LoadShader("vertex.vs","fragment.fs");
```

The LoadShader() function will load and compile the shader at runtime, making it ready to use.

We will now take a closer look at writing vertex programs and how they access the vertex data of 3D models.

## Vertex program (vertex shader)

A vertex shader processes each vertex of a 3D model. It's responsible for:

- Transforming vertex positions from model space to screen space and setting the output position to the built-in variable gl_Position
- Calculating lighting values per vertex
- Passing data to the fragment shader, such as transformed positions, normals, and texture coordinates

Now let's go back to the previous minimum vertex program. In the beginning, we have:

```
#version 330
```

The first line, #version 330, indicates that this shader program is intended for OpenGL version 3.3 or later. If your shader is designed specifically for mobile versions of OpenGL, such as OpenGL ES 3.0, you will need to specify the appropriate version with a directive like:

```
#version 300 es
```

Typically, after the versioning statement, we declare the input and output data for the vertex program. Since a vertex program is designed to process vertex data, its input consists of one or more vertex attributes from the vertex data:

```
layout(location = 0) in vec3 vertexPosition;
layout(location = 1) in vec3 vertexColor;
```

Table 6.2 lists the vertex attributes that are commonly supported:

| Attribute | Data type | Description |
| :--- | :--- | :--- |
| Vertex position | vec3 or vec4 | A 3-float or 4-float vector spatial position of the vertex in 3D or 4D space. |
| Vertex normal | vec3 | A 3-float vector represents the direction perpendicular to the surface at the vertex, used for lighting calculations. |
| Vertex color | vec3 or vec4 | Per-vertex color data, often interpolated across surfaces for gradient effects. Either vec3 for the (r, g, b) color channel or vec4 for the (r, g, b, a) color channel. |
| Vertex texture coordinate | vec2 | 2-float UV mapping coordinates for textures, determining how textures are mapped to the vertex. |
| Vertex tangent | vec3 | Used in advanced lighting and normal mapping techniques. |
| Vertex bitangent | vec3 | Also used in advanced lighting and normal mapping techniques. Together with the normal, they form a tangent space for transforming lighting data. |
| Bone weight | vec4 | Used in skeletal animation to define how much influence each bone has on a vertex. |
| Bone index | vec4 | Index of bone with influence on the vertex. The maximum number is usually 4. |

In fact, you can also define any purpose of data if the data type is supported by one of the following, as categorized into groups by their dimensionality and shown in Table 6.3:

| Categories | Supported data types |
|---|---|
| Scalar | float, int, uint |
| Vector | vec2, vec3, vec4, ivec2, ivec3, ivec4 |
| Matrix data | mat2, mat3, mat4 |

Table 6.3 - All supported data types

The graphic API facilitates loading your vertex data into the GPU and making it accessible to your vertex program, but it’s up to you to decide how to interpret and access the attributes in the vertex data. To do this, let’s find out how we can access attributes in the vertex data from the vertex program.

Since you can freely name variables in your vertex program, how does the program know which input variable corresponds to which vertex attribute in the actual vertex buffer passed to the shader?

The answer lies in the location specifier. The following figure demonstrates how to map input variables in your vertex program to specific vertex attributes in the vertex buffer:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_208_0.png)

Figure 6.2 - The vertex program uses a location specifier to map vertex attributes inside the vertex buffer

This flexibility allows the vertex program to process only the attributes it needs, even if the actual vertex format contains additional attributes. For example, a raylib vertex format typically includes vertex normal. However, in this minimal vertex program example, since we are not using vertex normal, we can simply ignore them in the shader.

The output variable specifies the type of data that needs to be passed to the fragment program when a pixel is ready to be drawn on the screen. Typically, at least two types of data are required – color and coordinate (position) of the pixel:

```
out vec3 FragColor;
```

This is the color we want to pass to the fragment program to draw the pixel. It will become the input variable of the same name in the fragment program.

Another critical piece of data is the coordinate used to draw the pixel. OpenGL provides several built-in variables for vertex programs, and gl_Position is one of the most important. This variable allows a vertex program to store the position of the current vertex projected into clip space. Every vertex shader must write to gl_Position for OpenGL to render geometry correctly.

To calculate the value of gl_Position, additional information from the game code is required. Specifically, you need details from the current SceneActor to compute the model transformation matrix. You also need data from the 3D camera to calculate the view and projection matrices.

If you're building your own 3D engine, you must provide this information from your game application code. The method for passing such data from the CPU to the GPU is through uniform variables. When you define a uniform variable in a vertex or fragment program, it might look like this:

```
uniform mat4 mvp;
```

You can set the value of any uniform variable from your C/C++ code with such an API:

```
int loc = GetShaderLocation(shader, "mvp");
SetShaderValue(shader, loc, &matrix, SHADER_UNIFORM_MAT4);
```

On the main application side, we can use the handy function GetShaderLocation() to retrieve an ID for any uniform variable by its name. Then we can use SetShaderValue() to pass data from the CPU to vertex or fragment programs running on the GPU.

Even better, raylib also provides some ready-to-use uniform variables. Each time a vertex or fragment program is loaded, raylib will scan the code and determine whether the shader needs to use some common data from the engine. Then, raylib will automatically make these uniform variables available to your vertex and fragment program without any of your efforts to call GetShaderLocation() and pass the data through SetShaderValue() on your own.
