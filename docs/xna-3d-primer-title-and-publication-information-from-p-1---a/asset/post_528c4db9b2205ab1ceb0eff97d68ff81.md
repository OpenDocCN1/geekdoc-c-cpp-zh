
The first step is creating a content processor to extract the skeleton and add the custom shader. Content processors are invoked at build time by Visual Studio when compiling game content and do not take part during game run time. XNA provides a template for processor projects in the “Add New Project” dialog, under Visual C#\XNA Game Studio 3.1\Content Pipeline Extension Library. I’ve created an example processor for the robot model:

```
[ContentProcessor(DisplayName = "AnimatedModel - XNA 3D Primer")]
public class AnimatedModelProcessor : ModelProcessor {
    public override ModelContent Process(NodeContent input,
        ContentProcessorContext context) {
        BoneContent skel = MeshHelper.FindSkeleton(input);
        IList<BoneContent> bones = MeshHelper.FlattenSkeleton(skel);

        MeshAnimationInfo ani = new MeshAnimationInfo();
        foreach (BoneContent bone in bones) {
            ani.BonesNames.Add(bone.Name, bones.IndexOf(bone));
            ani.BoneParent.Add(bones.IndexOf(bone), Parent as BoneContent);
            ani.BoneTransforms.Add(bone.Transform);
            ani.TransformsAbsolute.Add(Matrix.Invert(bone.AbsoluteTransform));
        }

        ModelContent model = base.Process(input, context);
        model.Tag = ani;

        return model;
    }

    protected override MaterialContent ConvertMaterial(MaterialContent material,
        ContentProcessorContext context) {
        String effectFile = Path.GetFullPath("Animation.fx");
        EffectMaterialContent effectMaterial = new EffectMaterialContent();
        effectMaterial.Effect = new ExternalReference<EffectContent>(effectFile);

        foreach (var texture in material.Textures)
            effectMaterial.Textures.Add(texture.Key, texture.Value);

        return base.ConvertMaterial(effectMaterial, context);
    }
}
```

The complete game code is available for download in the example solution as part of the “XNA_3D_Primer_PipelineProcessors” project.

The ContentProcessor Attribute identifies this class as a content processor. Since I only want to extend the default model processing, this class inherits XNA’s ModelProcessor class. The ModelProcessor class is the class that handled our robot model in the previous sections.

MeshHelper.FindSkeleton finds the root bone of the skeleton attached to the mesh being processed. A list of all bones, including the root bone, is loaded with MeshHelper.FlattenSkeleton. Once all bones are found, data about the bones and skeleton are copied into the custom class MeshAnimationInfo, defined in the Content Library project XNA_3D_Primer_Pipeline.Content project.

Each bone has four pieces of information needed. The first is simply a name to index mapping. In the robot model, the bones are given names like Head, RightShoulder, and RightArm to make it easy to find and manipulate the desired bone. Next, a list to map each bone to its parent is made. If a transform is applied to a bone, such as moving the RightShoulder, the same transform will need to be applied to the children, in this case, the RightArm. Although the bones are logically connected, XNA does not enforce any rules on how bones interact with each other; that is the job of the developer.

The last two items saved are transforms. The first is the bone transform, which tells you how the bone moved from the center to its proper location. Knowing the center of the bone is important for applying transforms. Look at your own arm and imagine if it rotated from the wrist instead of the elbow. This would be very convenient if you sought a job in a carnival, but it would be a problem in all other situations! The other transform is the inverse of the bone’s AbsoluteTransform. The AbsoluteTransform includes the bone’s transform from center, plus any parent bone transforms. By applying the inverse of this transform to the bone, we can “back out” any transformations and make it easy to add custom transforms. If custom transforms were applied without this step, it would break the ISROT rule, and things would not end up where expected.

The skeletal data is stored in the Model.Tag property, which is of type object and is intended to hold custom data. The XNA Framework doesn’t do anything with this property, except store and load it with the model.

The second method in AnimatedModelProcessor, ConvertMaterial, replaces the BasicEffect default shader with a custom shader named Animation.fx. There isn’t anything exciting happening here, except a loop that copies over the texture data to the new effect.

## Manipulating Bones at Run Time

Here is an example of setting the [W] and [S] keys to move the robot’s arm using the skeletal data loaded from the content processor:

```
protected override void LoadContent() {
    robot = Content.Load<Model>("Robot");
    robotAni = robot.Tag as MeshAnimationInfo;
    robotTransforms = new Matrix[robotAni.BoneTransforms.Count];
}

protected override void Update(GameTime gameTime) {
    KeyboardState keys = Keyboard.GetState();

    float eTime = (float)gameTime.ElapsedGameTime.TotalSeconds;

    if (keys.IsKeyDown(Keys.Escape))
        this.Exit();

    else if (keys.IsKeyDown(Keys.S))
        armAngle += 1f * eTime;

    else if (keys.IsKeyDown(Keys.W))
        armAngle -= eTime;

    armAngle = MathHelper.Clamp(armAngle, -1 * MathHelper.PiOver2, 0f);

    robotAni.BoneTransforms.CopyTo(robotTransforms);

    robotTransforms[robotAni.BoneNames["RightArm"]] =
        Matrix.CreateRotationY(armAngle)
        * robotTransforms[robotAni.BoneNames["RightArm"]];

    robotTransforms[robotAni.BoneNames["LeftArm"]] =
        Matrix.CreateRotationY(armAngle)
        * robotTransforms[robotAni.BoneNames["LeftArm"]];

    robotTransforms[robotAni.BoneNames["LeftShoulder"]] =
        Matrix.CreateRotationX(armAngle)
        * robotTransforms[robotAni.BoneNames["LeftShoulder"]];

    for (int i = 1; i < robotTransforms.Length; i++)
    {
        robotTransforms[i] = robotTransforms[i]
            * robotTransforms[robotAni.BoneParent[i]];
    }

    for (int i = 0; i < robotTransforms.Length; i++)
        robotTransforms[i] = robotAni.InverseBoneTransforms[i]
        * robotTransforms[i];

    camera.Update(gameTime);
    base.Update(gameTime);
}
protected override void Draw(GameTime gameTime)
{
    graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
    graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
        graphics.GraphicsDevice, VertexPositionColor.VertexElements);

    foreach (Effect effect in robot.Meshes["Robot"].Effects)
    {
        effect.Parameters["Bones"].SetValue(robotTransforms);
        effect.Parameters["View"].SetValue(camera.View);
        effect.Parameters["Projection"].SetValue(camera.Projection);
        effect.Parameters["World"].SetValue(robot.Bones["Robot"].Transform
            * camera.World);
    }

    robot.Meshes["Robot"].Draw();

    base.Draw(gameTime);
}
```

The complete game code is available for download in the example solution as part of the “8_Animation” project.

Figure 11 shows the animated robot model, though I recommend running the example code to see the animation in action:

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_34_0.png)

## Figure 11

In LoadContent the custom MeshAnimationInfo class is pulled out and the Matrix array robotTransforms to hold the bone manipulation transforms is initialized. It is important to note that the bones in the skeleton are not all of the bones in the Model.Bones array and have a different index from the copy there. The bones in the skeleton are the bones that affect the robot mesh and have indexes that match the vertex bone weight data used by the shader.

The bone manipulation logic is in the Update method, after the input handling code. The first step is to initialize the robotTransforms array with the default bone transforms using the BoneTransforms.CopyTo() method. Then custom transforms are created by first applying the custom transform, and then the bone's transform (order is key here). Next, all the bone transforms are combined with their parent transforms. (Notice that the loop starts from one -- the first bone is the root and has no parent.) Last, we need to make sure that our transforms are applied at the correct center points by using the list of inverse absolute transforms (again, order is key). Think of the last step as moving the bone back to the center, then to our new position.

In the Draw method, the final list of robotTransforms is passed to the custom shader through the Bones parameter. Since BasicEffect is no longer in use, setting the World, View, and Projection must be done with SetValue calls on the Parameters collection. This method also works with BasicEffect, and the properties are provided as convenience only.

The shader contains the code that will adjust each vertex given the list of transforms and the bone weight data for each vertex. The code for the Animation.fx shader is written in High Level Shader Language (HLSL) and is a C-like language for creating custom shaders easily. Covering HLSL in full is beyond the scope of this Wrox Bloc, but I will walk through the points needed for skeletal animation:

```
float4x4 World;
float4x4 View;
float4x4 Projection;
```
