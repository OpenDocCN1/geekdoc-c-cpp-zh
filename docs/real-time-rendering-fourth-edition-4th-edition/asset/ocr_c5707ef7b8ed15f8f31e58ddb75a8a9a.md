![](bbox=[0.238, 0.188, 0.728, 0.368])

Figure 10.25. The earth with equally spaced latitude and longitude lines, as opposed to the traditional Mercator projection. (Image from NASA's "Blue Marble" collection.)

projection mathematics is simple, it might not be efficient, as transcendental functions such as arccosine are costly on GPUs.

# 10.4.2 Sphere Mapping

Initially mentioned by Williams (1989), and independently developed by Miller and Hoffman [1212], _sphere mapping_ was the first environment mapping technique supported in general commercial graphics hardware. The texture image is derived from the appearance of the environment as viewed orthographically in a perfectly reflective sphere, so this texture is called a _sphere map_. One way to make a sphere map of a real environment is to take a photograph of a shiny sphere, such as a Christmas tree ornament. See Figure 10.26.

The resulting circular image is also called a _light probe_, as it captures the lighting situation at the sphere's location. Photographing spherical probes can be an effective

![](bbox=[0.212, 0.67, 0.752, 0.808])

Figure 10.26. A sphere map (left) and the equivalent map in latitude-longitude format (right).