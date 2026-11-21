16. On the **Build** menu, click **Build Solution**. The class should compile cleanly, but correct any errors that are reported and rebuild the solution if necessary.

> **Note** If you are using Visual C# 2010 Express and the **Build** menu is not visible, on the **Tools** menu click **Settings**, and then click **Expert Settings**.

17. If you are using Visual C# 2010 Express, on the **File** menu, click **Save All**. If the **Save Project** dialog box appears, click **Save**.

In the next exercise, you will test the **Tree<TItem>** class by creating binary trees of integers and strings.

# Test the **Tree<TItem>** class

+   1. In **Solution Explorer**, right-click the BinaryTree solution, point to **Add**, and then click **New Project**.

> **Note** Make sure you right-click the BinaryTree solution rather than the BinaryTree project.

+   2. Add a new project using the Console Application template. Name the project **BinaryTreeTest**. Set the **Location** to **\\Microsoft Press\\Visual CSharp Step By Step\\Chapter 18** under your Documents folder, and then click **OK**.

> **Note** Remember that a Visual Studio 2010 solution can contain more than one project. You are using this feature to add a second project to the BinaryTree solution for testing the **Tree<TItem>** class. This is the recommended way of testing class libraries.

+   3. Ensure that the BinaryTreeTest project is selected in **Solution Explorer**. On the **Project** menu, click **Set as Startup Project**.

The BinaryTreeTest project is highlighted in **Solution Explorer**. When you run the application, this is the project that will actually execute.

+   4. Ensure that the BinaryTreeTest project is still selected in **Solution Explorer**. On the **Project** menu, click **Add Reference**. In the **Add Reference** dialog box, click the **Projects** tab. Select the **BinaryTree** project, and then click **OK**.

The BinaryTreeTest assembly appears in the list of references for the BinaryTreeTest project in **Solution Explorer**. You will now be able to create **Tree<TItem>** objects in the BinaryTreeTest project.