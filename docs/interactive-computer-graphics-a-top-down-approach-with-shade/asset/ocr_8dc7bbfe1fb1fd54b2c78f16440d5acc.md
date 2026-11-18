```
void display(void)
{
    glClear(GL_COLOR_BUFFER_BIT);
    for(i=0; i<num_particles; i++)
    {
        point_colors[i+24] = colors[particles[i].color];
        points[i+24] = particles[i].position;
    }
    glBindBuffer(GL_ARRAY_BUFFER, buffers[0]);
    glBufferData(GL_ARRAY_BUFFER, sizeof(points) + sizeof(colors)NULL,
                 GL_DYNAMIC_DRAW);
    glBufferSubData(GL_ARRAY_BUFFER, 0, sizeofpoints,points);
    glBufferSubData(GL_ARRAY_BUFFER, sizeof(points), sizeof(colors),colors);
    glDrawArrays(GL_POINTS, 24, num_particles);
    glutSwapBuffers();
}
```

where the colors are stored in an array colors

```
typedef color4 vec4;
color4 colors[8] = {color4(0.0,0.0,0.0, 1.0), color4(1.0,0.0,0.0, 1.0),
                    color4(1.0,1.0,0.0, 1.0), color4(0.0,1.0,0.0, 1.0),
                    color4(0.0,0.0,1.0, 1.0), color4(1.0,0.0,1.0, 1.0),
                    color4(0.0,1.0,1.0, 1.0), color4(1.0,1.0,1.0, 1.0)};
```

# 9.6.2 Updating Particle Positions

We use the idle callback to update the particle positions using the elapsed time and
Euler integration:

```
float last_time, present_time;
void idle(void)
{
    int i, j;
    float dt;
    present_time = glutGet(GLUT_ELAPSED_TIME); /* in milliseconds */
    dt = 0.001*(present_time - last_time); /* in seconds */
    for(i=0; i<num_particles; i++)
    {
        for(j=0; j<3; j++)
        {
            particles[i].position[j]+=dt*particles[i].velocity[j];
            particles[i].velocity[j]+=dt*forces(i,j)/particles[i].mass;
        }
    }
}
```