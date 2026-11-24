# Re-adoption of type orphans

If there are several levels of inclusion (recall that %include works transitively), then it would be possible for the above type tree * to be included into the main script from a different file to that which exported flatten_tree. Thus, the main script can "re-adopt" type orphans that would otherwise be without a parent from the most immediately included file. However, the file which exported the function flatten_tree must have had the type definition for tree * in scope: and both the main script file and the file which exported the function must derive the type definition from the same source file. Miranda always recognizes when the same file has been included, however indirectly. Figure 9.2 illustrates a re-adoption of the type tree.m, thus solving the type orphan problem seen in Figure 9.1.

![](bbox=[0.156, 0.396, 0.856, 0.746])

Figure 9.2 Re-adoption of a type orphan.