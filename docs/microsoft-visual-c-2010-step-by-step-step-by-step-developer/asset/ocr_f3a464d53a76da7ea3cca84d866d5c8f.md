2. On the Project menu, click Add Reference. In the Add Reference dialog box, click the Browse tab. Move to the folder \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 18\\BinaryTree\\BinaryTree\\bin\\Debug, click BinaryTree.dll, and then click OK.

The BinaryTree assembly is added to the list of references shown in Solution Explorer.

3. In the Code and Text Editor window displaying the Program.cs file, add the following directive to the top of the Program.cs file:

using BinaryTree;

This namespace contains the Tree<TItem> class.

4. Add a method called InsertIntoTree to the Program class after the Main method. This should be a static method that takes a Tree<TItem> variable and a params array of TItem elements called data.

The method definition should look like this:

static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data)
{
}

> **Tip** An alternative way of implementing this method is to create an extension method of the Tree<TItem> class by prefixing the Tree<TItem> parameter with the this keyword and defining the InsertIntoTree method in a static class, like this:
> 
> public static class TreeMethods
> {
>     public static void InsertIntoTree<TItem>(this Tree<TItem> tree,
>         params TItem[] data)
>     {
>         ...
>     }
>     ...
> }
> 
> The principal advantage of this approach is that you can invoke the InsertIntoTree method directly on a Tree<TItem> object rather than pass the Tree<TItem> in as a parameter. However, for this exercise, we will keep things simple.

5. The TItem type used for the elements being inserted into the binary tree must implement the IComparable<TItem> interface. Modify the definition of the InsertIntoTree method and add the appropriate where clause, as shown in bold type in the following code:

static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data) where TItem :
    IComparable<TItem>
{