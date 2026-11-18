Figure 5.34 shows an approximation to the sphere drawn with this code. We now turn to adding lighting and shading to our sphere approximation.

![](bbox=[0.725, 0.115, 0.915, 0.265])

FIGURE 5.34 Sphere approximations using subdivision.

# 5.7 SPECIFYING LIGHTING PARAMETERS

For many years, the Blinn-Phong lighting model is the standard in computer graphics. It was implemented in hardware and was specified as part of the OpenGL fixed-functionality pipeline. With the present emphasis on shaders, we are free to implement other lighting models with no loss of efficiency. We can also choose where to apply a light model. Consequently, we must specify a group of lighting and material parameters and then either use them in the application code or send them to the shaders.

# 5.7.1 Light Sources

In Section 5.2. we introduced four types of light sources: ambient, point, spotlight, and distant. However, because spotlights and distant light sources can be derived from a point source, we will focus on point sources and ambient light. An ideal point source emits light uniformly in all directions. To get a spotlight from a point source, we need only limit the directions of the point source and make the light emissions follow a desired profile. To get a distant source from a point source, we need to allow the location of the source to go to infinity so the position of the source becomes the direction of the source. Note that this argument is similar to the argument that parallel viewing is the limit of perspective viewing as the center of projection moves to infinity. As we argued in deriving the equations for parallel projections, we will find it easier to derive the equations for lighting with distant sources directly rather than by taking limits.

Although the contribution of ambient light is the same everywhere in a scene, ambient light is dependent on the sources in the environment. For example, consider a closed room with a single white point source. When the light is turned off, there is no light in the room of any kind. When the light is turned on, at any point in the room that can see the light source there is a contribution from the light hitting surfaces directly contributing to the diffuse or specular reflection we see at that point. There is also a contribution from the white light bouncing off of multiple surfaces in the room and giving a contribution that is almost the same at every point in the room. It is this latter contribution that we call ambient light. Its color depends not only on the color of the source but also on the reflective properties of the surfaces in the room. Thus if the room has red walls, we would expect the ambient component to have a dominant red component. However, the existence of an ambient component to the shade we see on a surface is ultimately tied to the light sources in the environment and hence becomes part of the specification of the sources.

For every light source, we must specify its color and either its location or its direction. As in Section 5.2, the color of a source will have three components—diffuse, specular, and ambient—that we can specify for a single light as