| Operator | Description | Example | Explanation |
| :--- | :--- | :--- | :--- |
| * | zero or more | S* | zero or more specular bounces |
| + | one or more | D+ | one or more diffuse bounces |
| ? | zero or one | S? | zero or one specular bounces |
| \| | either/or | D\|SS | either a diffuse or two specular bounces |
| () | group | (D\|S)* | zero or more of diffuse or specular |

Table 11.1. Regular expression notation.

arrive at the eye. Note that with a basic rendering system, point lights have no physical representation. Giving lights geometry would yield a system L(D|S)?E, in which light can also then go directly to the eye.

If environment mapping is added to the renderer, a compact expression is a little less obvious. Though Heckbert's notation reads from light to eye, it is often easier to build up expressions going the other direction. The eye will first see a specular or diffuse surface, (S|D)E. If the surface is specular, it could also then, optionally, reflect a (distant) specular or diffuse surface that was rendered into the environment map. So, there is an additional potential path: ((S|D)?S|D)E. To count in the path where the eye directly sees the light, add in a ? to this central expression to make it optional, and cap with the light itself: L((S|D)?S|D)?E.

This expression could be expanded to LE|LSE|LSSE|LDSE|LDSE, which shows all the possible paths individually, or the shorter L(D|S)?SE. Each has its uses in understanding relationships and limits. Part of the utility of the notation is in expressing algorithm effects and being able to build off of them. For example, L(S|D) is what is encoded when an environment map is generated, and SE is the part that then accesses this map.

The rendering equation itself can be summarized by the simple expression L(D|S)* E, i.e., photons from the light can hit zero to nearly infinite numbers of diffuse or specular surfaces before reaching the eye.

Global illumination research focuses on methods for computing light transport along some of these paths. When applying it to real-time rendering, we are often willing to sacrifice some quality or correctness for efficient evaluation. The two most common strategies are to simplify and to precompute. For instance, we could assume that all the light bounces before the one reaching the eye are diffuse, a simplification that can work well for some environments. We could also precalculate some information about inter-object effects offline, such as generating textures that record illumination levels on surfaces, then in real time perform only basic calculations that rely on these stored values. This chapter will show examples of how these strategies can be used to achieve a variety of global illumination effects in real time.