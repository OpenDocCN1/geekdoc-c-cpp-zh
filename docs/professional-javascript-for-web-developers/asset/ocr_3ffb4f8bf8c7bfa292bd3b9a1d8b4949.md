# # WEBGL

WebGL is a 3D context for canvas. Unlike other web technologies, WebGL is not specified by the W3C. Instead, the Khronos Group is developing the specification. According to its website, “The Khronos Group is a not for profit, member-funded consortium focused on the creation of royalty-free open standards for parallel computing, graphics and dynamic media on a wide variety of platforms and devices.” The Khronos Group has also worked on other graphics APIs, such as OpenGL ES 2.0, which is the basis for WebGL in the browser.

3D graphics languages such as OpenGL are complex topics, and it is beyond the scope of this book to cover all concepts. Familiarity with OpenGL ES 2.0 is recommended for using WebGL as a lot of concepts map directly.

This section assumes a working knowledge of OpenGL ES 2.0 concepts and simply attempts to describe how certain parts of OpenGL ES 2.0 have been implemented in WebGL. For more information on OpenGL, please visit www.opengl.org and for an excellent series of WebGL tutorials, please visit www.learningwebgl.com.

# ## Typed Arrays

Since WebGL deals with complex calculations requiring predictable precision, standard JavaScript numbers do not work. Instead, WebGL introduces the concept of typed arrays, which are arrays whose items are set to be values of a particular type.

At the core of typed arrays is a type called ArrayBuffer. An ArrayBuffer object represents a specified number of bytes in memory but does not specify the type to treat the bytes. All you can do with an ArrayBuffer is allocate a certain number of bytes for use. For example, the following allocates 20 bytes:

```
var buffer = new ArrayBuffer(20);
```

Once the ArrayBuffer is created, all you can do with the object itself is retrieve the number of bytes contained within by accessing the byteLength property:

```
var bytes = buffer.byteLength;
```

Although the ArrayBuffer object itself isn't very interesting, its use is extremely important to WebGL and is made more interesting when you use views.

# ## Views

An array buffer view is a particular way of using the bytes within an array buffer. The most generic view is DataView, which allows you to select a subset of bytes in an ArrayBuffer. To do so, create a new instance of DataView and pass in the ArrayBuffer, an optional byte offset from which to select, and an optional number of bytes to select. For example:

```
//create a new view over the entire buffer
var view = new DataView(buffer);
```

```
//create a new view starting with byte 9
```