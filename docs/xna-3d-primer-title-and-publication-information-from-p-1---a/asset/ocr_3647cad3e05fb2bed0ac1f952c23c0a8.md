```
protected override void Update(GameTime gameTime) {
    KeyboardState keys = Keyboard.GetState();
    if (keys.IsKeyDown(Keys.Escape))
        this.Exit();
    base.Update(gameTime);
}
```

```
protected override void Draw(GameTime gameTime) {
    graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
    graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
        graphics.GraphicsDevice, VertexPositionColor.VertexElements);
    BasicEffect effect = new BasicEffect(graphics.GraphicsDevice, null);
    effect.VertexColorEnabled = true;
    effect.Projection = cameraProjection;
    effect.View = cameraView;
    effect.World = Matrix.Identity;
    effect.Begin();
    foreach (EffectPass pass in effect.CurrentTechnique.Passes) {
        pass.Begin();
        effect.GraphicsDevice.DrawUserPrimitives<VertexPositionColor>(
            PrimitiveType.TriangleStrip, diamond, 0, diamond.Length - 2);
        pass.End();
    }
    effect.End();
    base.Draw(gameTime);
}
```

This code is available for download in the example solution as part of the “1_3D_Overview” project.

The class starts by creating a GraphicsDeviceManager, which provides access to the video card. In Initialize, the PreferredBackBufferHeight and PreferredBackBufferWidth properties are set to the desired window height and width, respectively. The next lines describe the camera, which is covered in detail later, but for now, know that the projection is the lens of the camera and the view is the position and orientation.

In LoadContent you create a simple list of vertices with color information. A vertex is a point on a polygon, and in this case, it is a polygon of a three-dimensional diamond. It is common in 3D programming to refer to a vertex collection as a mesh. A model refers to a mesh or collection of meshes with color or texture data, and possibly animation data as well.

In the Draw method, setting the VertexDeclaration tells the GraphicsDevice what type of data is being sent. Before the data can be displayed, a basicEffect shader is configured.

A shader is code that will run on the GPU of the graphics adapter, saving the CPU for other tasks such as physics calculations, input handling, artificial intelligence, and so on. Shaders for XNA are written in High-Level Shader Language (HLSL), which is similar to C. Shaders commonly have the extension .fx.