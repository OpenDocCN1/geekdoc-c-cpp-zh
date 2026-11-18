There is one additional step we should take. The diffuse term only makes sense if the dot product is nonnegative, so we must modify the calculation to

```
```
color4 diffuse;
float d = dot(n, normalize(light_position));
if (d>0) diffuse = product(light_diffuse, reflect_ambient)*d;
else diffuse = vec4(0.0, 0.0, 0.0, 1.0);
```
```

For a distant light source, the diffuse contribution at each vertex is identical, so we need do only one diffuse calculation per polygon, and thus interpolative and constant diffuse shading are the same.

For a finite or near source, we have two choices: We either compute a single diffuse contribution for the entire polygon and use constant shading, or we compute the diffuse term at each vertex and use interpolative shading. Because we are working with triangles, the normal is the same at each vertex, but with a near source the vector from any point on the polygon to the light source will be different. If we use a single color, we can use the point at the center of the triangle to compute the direction:

```
```
point4 v = (1.0/3.0)*( v0 + v1 + v2);
vector4 light_vector = light_position - v;
float d = dot(n, normalize(light_vector));
if (d>0) diffuse = product(light_diffuse, reflect_ambient)*d;
else diffuse = vec4(0.0, 0.0, 0.0, 1.0);
```
```

The calculation for the specular term appears to be similar to the calculation for the diffuse, but there is one tricky issue. We need to compute the halfway vector. For a distance source, the light position becomes a direction, so

```
```
vec4 half = normalize(light_position + view_direction);
```
```

The view direction is a vector from a point on the surface to the eye. The default is that the camera is at the origin in object space, so for a vertex v, the vector is

```
```
vec4 origin = vec4(0.0, 0.0, 0.0, 1.0);
vec4 view_direction = v - origin;
```
```

Thus, even though each triangle has a single normal, there is a different halfway vector for each vertex, and consequently the specular term will vary across the surface as the rasterizer interpolates the vertex shades. The specular term for vertex v can be computed as

```
```
color4 specular;
float s = dot(half, n);
```
```