# # Flush Buffer Range Extension

When your application unmaps a vertex buffer, the OpenGL implementation may copy the full contents of the buffer to the graphics hardware. If your application changes only a subset of a large buffer, this is inefficient. The APPLE_flush_buffer_range extension allows your application to tell OpenGL exactly which portions of the buffer were modified, allowing it to send only the changed data to the graphics hardware.

To use the flush buffer range extension, follow these steps:

+   1. Turn on the flush buffer extension by calling glBufferParameteriAPPLE.
+   
+   glBufferParameteriAPPLE(GL_ARRAY_BUFFER, GL_BUFFER_FLUSHING_UNMAP_APPLE, GL_FALSE);
+   
+   This disables the normal flushing behavior of OpenGL.

+   2. Before you unmap a buffer, you must call glFlushMappedBufferRangeAPPLE for each range of the buffer that was modified by the application.
+   
+   void glFlushMappedBufferRangeAPPLE(enum target, intptr offset, sizeiptr size);
+   
+   target is the type of buffer being modified; for vertex data it's ARRAY_BUFFER.
+   
+   offset is the offset into the buffer for the modified data.
+   
+   size is the length of the modified data in bytes.

+   3. Call glUnmapBuffer. OpenGL unmaps the buffer, but it is required to update only the portions of the buffer your application explicitly marked as changed.

For more information see the APPLE_flush_buffer_range specification.

# # Vertex Array Range Extension

The vertex array range extension (APPLE_vertex_array_range) lets you define a region of memory for your vertex data. The OpenGL driver can optimize memory usage by creating a single memory mapping for your vertex data. You can also provide a hint as to how the data should be stored: cached or shared. The cached option specifies to cache vertex data in video memory. The shared option indicates that data should be mapped into a region of memory that allows the GPU to access the vertex data directly using DMA transfer. This option is best for dynamic data. If you use shared memory, you'll need to double buffer your data.

You can set up and use the vertex array range extension by following these steps:

+   1. Enable the extension by calling glEnableClientState and supplying the GL_VERTEX_ARRAY_RANGE_APPLE constant.

+   2. Allocate storage for the vertex data. You are responsible for maintaining storage for the data.

+   3. Define an array of vertex data by calling a function such as glVertexPointer. You need to supply a pointer to your data.

+   4. Optionally set up a hint about handling the storage of the array data by calling the function glVertexArrayParameteriAPPLE.