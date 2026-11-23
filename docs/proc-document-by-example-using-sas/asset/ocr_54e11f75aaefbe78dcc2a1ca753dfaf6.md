# A Common Mistake

The COPY TO statement permits WHERE= option statements, just as REPLAY does. They work exactly the same here; all variables including underscore variables and BY-group variables, if applicable, can be used in WHERE= statements.

If you are copying within the same document, be careful not to make the source an ancestor of the destination folder. Although it is unlikely that you would do this deliberately, it is easy to make this type of mistake when working with the top-level folder. Program 6.13 demonstrates this error.

```
Program 6.13: Attempting to Copy a Folder to a Subfolder of Itself
proc document name=mylib.firstdoc;
   make graphs_only;
  * problem *
  copy where=(_type_ = (Graph)) to graphs_only;
  /* OK - source path (univariate) is not an ancestor to
     destination graphs_only*/
  copy univariate#1(where=(_type_='Graph')) to graphs_only#1;
  quit;
```

Although it might seem that we are transferring only files, not folders, SAS produces an error message:

![](bbox=[0.02, 0.37, 0.76, 0.44])

This error is occurring because the ^ folder is the ancestor of the folder make_graph.

Sometimes you might want to copy output from a document into a new folder in that same document. But doing so would violate the rule about the source path being the ancestor of the destination path. How can this issue be worked around? One preventative measure is to make it a habit to store output in a subfolder from the outset, as illustrated in Program 6.14.

Using the example from Chapter 3, if Program 3.1 had been written as follows, then it would be easy to move information from the folder chapter3#1 to the folder graphs_only#1 because the source path, \chapter3 is no longer the destination of the ancestor path, “graphics_dir”.

```
Program 6.14: Storing Output In a Subfolder
ods document name=mylib.betterdoc path=(dir^chapter3 label='Redone');
* code from program 3.1 */
ods document close;
```

Another advantage to storing each run of your code in a separate folder is that it becomes easier to manage because you could then give each folder its own descriptive label. The folders can then be copied, moved, deleted, or generally managed as a distinct unit without inadvertently affecting your other analyses.

Another possibility is to create the target folder in another document, as demonstrated in Program 6.15. Then, there would be no conflict between the source and destination folders.

```
Program 6.15: Creating the Target Folder in Another Document
proc document name=mylib.allgraphs(write
   label='Graphics Objects from Mylib.firstdoc';
   graphics_dir;
   run;
```