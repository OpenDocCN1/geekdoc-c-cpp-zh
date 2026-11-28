by default. This helps keep your project light weight. Instead, you're provided with access to the most common parts, and you can reference other pieces as the need arises.

Unfortunately, the times that you realize that you're missing a reference is usually when you're following someone else's example code or tutorial, and they'll just start using a class. You may try to add a using directly, only to discover that the compiler seems to be unable to find the type you're looking for.

So you go do a Google search for the type name, leading you to the msdn.microsoft.com site, where you see that the class does in fact exist, and the person wasn't making stuff up. But you have no clue where it actually is. In most cases, it is in one of these extra .NET assemblies, and you simply need to add a reference to the right thing.

Of course, the first step is to find out which .NET assembly you actually need to reference. If you're looking at the type's page on msdn.microsoft.com, you can usually see near the top, something that lists the type's assembly. That's the one we want to add.

To add a reference to one of these existing .NET Framework components, you'll follow similar steps to what you did to add a reference to any other project.

Step 1. In the Solution Explorer, go to the project that's missing the assembly and find its References node inside of it. Right-click on that node and click Add Reference....

![](bbox=[0.52, 0.436, 0.953, 0.586])

The Reference Manager dialog will appear. Switch to the Assemblies tab on the left and look for the correct assembly under either Framework or Extensions.

Select the assembly that you want to add and press OK. Once this is done, you'll now see the new assembly added to your project under the References node of your project in the Solution Explorer.

Step 2. Like when we added a project before, you'll still need to add the necessary using directives to your code if you want to be able to use the common, unqualified name of various types.

# Adding a DLL

It is really common to get executable code, packaged in a DLL. They are versatile and widespread, and so the chances of eventually needing to bring in a DLL to your project is fairly high.

Adding a reference to an existing DLL is pretty easy to do. It follows steps that are similar to what we've seen in adding a reference to an existing project or a component of the .NET Framework.

Step 1. We start by going to the Solution Explorer, and under our project node, right-click on the References node and choose Add Reference....

This will bring up the Add Reference dialog like we've seen with adding other types of references. Click on the Browse button at the bottom, and then browse to find the DLL that you want to add a reference to. When you've selected it, press OK to close the dialog.

You should now see the DLL under the References node of your project in the Solution Explorer.