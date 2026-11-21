This sounds curious, but, in fact, methods such as Clone depend on this feature. For example, the statement Clone.radius = this.radius; works only because the private radius field in the Clone object is accessible from within the current instance of the Circle class. So, private actually means private to the class rather than private to an object. Don't confuse private with static, however. If you simply declare a field as private, each instance of the class gets its own data. If a field is declared as static, each instance of the class shares the same data.

# To use value parameters and reference parameters

+   1. Start Microsoft Visual Studio 2022, if it is not already running.

+   2. Open the Parameters solution, which is located in the \\Microsoft Press\\VCSBS\\Chapter 8\\ Parameters folder in your Documents folder.

The project contains three C# code files: Pass.cs, Program.cs, and WrappedInt.cs.

+   3. Display the Pass.cs file in the Code and Text Editor window.

This file defines a class called Pass that is currently empty apart from a // TODO: comment.

> Tip You can use the Task List window to locate all // TODO: comments in a solution.

+   4. Add a public static method called Value to the Pass class, replacing the // TODO: comment. This method should accept a single int parameter (a value type) called param and have the return type void. The body of the Value method should simply assign the value 42 to param, as shown in bold type in the following code example:

namespace Parameters
{
    class Pass
    {
        public static void Value(int param)
        {
            param = 42;
        }
    }
}

> Note You're defining this method using the static keyword to keep the exercise simple. You can call the Value method directly on the Pass class without first creating a new Pass object. The principles illustrated in this exercise apply in the same manner to instance methods.