# Vertex Array Objects (VAOs)

+   - VAOs store data for geometric object

+   - VAO identified by name, which is integer of type GLuint

+   - create one or more VAOs by generating VAO names via glGenVertexArrays

+   - VAO initialized as follows:

+   1. bind specific VAO for initialization via glBindVertexArray

+   2. update VBOs associated with VAO, and specify layout and format of VBO data and its correspondence with vertex attributes for rendering via glVertexAttribPointer

+   - data in VAO rendered as follows:

+   1. bind VAO for use in rendering via glBindVertexArray

+   2. draw content of currently enabled arrays via glDrawArrays

+   - only enabled attributes will be used for rendering (where attributes are enabled with glEnableVertexAttribArray)