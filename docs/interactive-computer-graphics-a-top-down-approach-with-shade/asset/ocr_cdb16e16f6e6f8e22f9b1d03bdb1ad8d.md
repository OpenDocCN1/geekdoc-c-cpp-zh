```
point4 vertices[6*N];

glDrawArrays(GL_TRIANGLES, 0, 6*N);
```

we send 6N vertices to the GPU. If we instead set our vertices as a triangle strip, then these two lines of code become

```
point4 vertices[2*N+2];

glDrawArrays(GL_TRIANGLE_STRIP, 0, 2*N+2);
```

Not only are we sending less data and requiring less of the GPU's memory, but the GPU will render the triangles much faster as a triangle strip as opposed to individual triangles. For a 1 x M mesh, we can easily construct the array for a triangle strip. For an N x M mesh, the process is more complex. Although it would be simple to repeat the process for the 1 x M mesh N times, setting up N triangle strips, this approach would have us repeatedly sending data to the GPU. What we need is a single triangle strip for the entire mesh. Exercises 4.22 and 4.23 outline two approaches.

# 4.9.3 Walking Through a Scene

The next step is to specify the camera and add interactivity. In this version, we use perspective viewing, and we allow the viewer to move the camera by pressing the x, X, y, Y, z, and Z keys on the keyboard, but we have the camera always pointing at the center of the cube. The LookAt function provides a simple way to reposition and reorient the camera.

The changes that we have to make to our previous program in Section 4.4 are minor. We define an array viewer[3] to hold the camera position. Its contents are altered by the simple keyboard callback function keys as follows:

```
void keys(unsigned char key, int x, int y)
{
if(key == 'x') viewer[0] -= 1.0;
if(key == 'X') viewer[0] += 1.0;
if(key == 'y') viewer[1] -= 1.0;
if(key == 'Y') viewer[1] += 1.0;
if(key == 'z') viewer[2] -= 1.0;
if(key == 'Z') viewer[2] += 1.0;
glutPostRedisplay();
}
```

The display function calls LookAt using viewer for the camera position and uses the origin for the at position. The cube is rotated, as before, based on the mouse input. Note the order of the function calls in display that alter the model-view matrix: