# Figure 3.31: Adding a Specular Parameter to FirstMaterial

+   3. Click Apply .

+   4. Open each of the three material instances we created and now notice that the Specular property is there and can be altered. Set a new value for Specular by checking the check box and entering a value (or click and drag the number bar left or right to get a sliding-scale effect) and notice the material's specular properties change.

![](bbox=[0.18, 0.3, 0.82, 0.56])

# Figure 3.32: Material Instance with Parameters

This is an example of the power of using material instances. Any changes made to the parent material propagate to the children. This way, all instances that share a common parent can have new properties added to them simply by adding them to the parent material.

Material instances are also powerful for another reason. Their parameter values can be changed at runtime. This means you can change the appearance of a material instance during the game.

Now that we have experience creating materials and material instances, it's time to become familiar with the different types of lights available in Unreal Engine.

# Working with Lights in Unreal Engine