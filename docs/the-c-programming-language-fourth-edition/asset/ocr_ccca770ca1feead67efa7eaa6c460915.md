As written, this parameterized shape hierarchy is too verbose for real use.
That could be addressed using default template arguments (§25.2.5).
However, the verbosity is not the main problem. If only one combination of
Color_scheme and Canvas is used in a program, the amount of code
generated is almost exactly the same as would have been generated for the
unparameterized equivalent. The “almost” comes because the compiler will
suppress code generation for the definitions of unused non-virtual member
functions of a class template. However, if N combinations of
Color_scheme and Canvas are used in a program, the code for every
virtual function will be replicated N times. Because a graphics hierarchy is
likely to have many derived classes, many member functions, and many
complicated functions, the result is likely to be massive code bloat. In
particular, the compiler cannot know whether a virtual function is used or
not, so it must generate code for all such functions and for all functions
called by such functions. Parameterizing a huge class hierarchy with many
virtual member functions is typically a poor idea.

For this shape example, the Color_scheme and Canvas parameters are
unlikely to affect the interface much: most member functions will not have
them as part of their function type. These parameters are an
“implementation detail” that escaped into the interface – with likely serious
performance implications. It is not really the whole hierarchy that needs
those parameters; it is a few ptgl0564057

configuration functions and (most likely) a few lower-level
drawing/rendering functions. It is generally not a good idea to
“overparameterize” (§23.4.6.3): try to avoid parameters that affect only a
few members. If only a few member functions are affected by a parameter,
try to make those function templates with that parameter. For example:

```
class Shape {
template<typename Color_scheme , typename Canvas>
void configure(const Color_scheme&, const Canvas&);
// ...
```