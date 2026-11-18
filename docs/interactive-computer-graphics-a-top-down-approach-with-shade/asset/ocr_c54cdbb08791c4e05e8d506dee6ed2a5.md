This approach is workable but has limitations. One is that we need separate rendering and rotation functions for each type of object. A second is that the implementation part of the code is accessible to application programs. C++ classes solve both of these problems. A C++ class can have public, private, and protected members. The public members are similar to the members of C struct and can be altered by any function. The private members neither are visible to nor can be altered by a function that uses the class. The protected members are visible to classes within the same hierarchy. A programmer can also declare classes to be friends to give access to specific classes. Thus, in C++, we define the cube as

```
class cube
{
public:
    vec4 color;
    mat4 model;
private:
    /* implementation goes here */
}
```

thereby protecting and hiding the details of the implementation. Furthermore, C++ classes allow us to have members that are functions or methods. Once we add such functions, the object-orientation becomes clearer. Suppose that we add member functions to the public part of the cube class as follows:

```
void render();
void translate(float x, float y, float z);
void rotate(float theta, float axis_x, float axis_y,
            float axis_z);
```

Now an application program could create, translate, rotate, and render a cube through the following code:

```
cube a;
a.rotate(45.0, 1.0, 0.0, 0.0);
a.translate(1.0, 2.0, 3.0);
a.render();
```

Conceptually, this code assumes that an instance of the cube “knows” how to rotate itself and that by executing the code a.rotate, we are sending a message to a cube object that we would like it to carry out such a rotation. We could easily write an implementation of the rotation and translation methods that would use our rotation and translation functions to change the matrix method of the cube object.

It is less clear what a function call such as a.render really does. Each instance of an object persists and can be altered by further code in the application program. What is most important is that we have created an object that continues to exist somewhere