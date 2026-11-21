+   - If you want to continue to the next chapter
+     Keep Visual Studio 2010 running, and turn to Chapter 14.
+   - If you want to exit Visual Studio 2010 now
+     On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

# # Chapter 13 Quick Reference

| To | Do this |
|---|---|
| Declare an interface | Use the interface keyword. For example:
interface IDemo
{
 string Name();
 string Description();
} |
| Implement an interface | Declare a class using the same syntax as class inheritance, and then implement all the member functions of the interface. For example:
class Test : IDemo
{
 public string IDemo.Name()
 {
 ...
 }
 public string IDemo.Description()
 {
 ...
 }
} |
| Create an abstract class that can be used only as a base class, containing abstract methods | Declare the class using the abstract keyword. For each abstract method, declare the method with the abstract keyword and without a method body. For example:
abstract class GrazingMammal
{
 abstract void DigestGrass();
 ...
} |
| Create a sealed class that cannot be used as a base class | Declare the class using the sealed keyword. For example:
sealed class Horse
{
 ...
} |