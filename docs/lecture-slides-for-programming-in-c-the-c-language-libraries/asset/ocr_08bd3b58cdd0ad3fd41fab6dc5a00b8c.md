```
6   GLuint vao = 0;

96  void refresh(GLFWwindow* window) {
97      glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
98      glBindVertexArray(vao);
99      glDrawArrays(GL_TRIANGLES, 0, 3);
100     glfwSwapBuffers(window);
101 }
```