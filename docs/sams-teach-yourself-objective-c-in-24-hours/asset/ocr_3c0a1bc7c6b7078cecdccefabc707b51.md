# Local and Remote Repositories for Git

If you create a git repository as shown previously in Figure 4.5, you'll want to see it and be able to use it within Xcode. However, you won't see it in the Finder. It is a hidden file (starting with a period) inside your project's directory. That way, if you move the directory elsewhere, you'll still have your repository. However, if you move the individual files, you'll lose the repository unless you go back and show invisible files and move it.

Git (including the Git interface in Xcode) enables you to manage remote repositories as well as a local one. The most common way of doing this is to clone a remote repository. You can then work on your local copy and, when you are ready, synchronize it back to the remote version. This is described at the end of this hour in “Using a Remote Repository.”

![](bbox=[0.05, 0.35, 0.85, 0.68])

FIGURE 4.7 View the app on the simulator.

After you start to use Git, you will see what it can do (and how you can do it).

> > **Use Git to Track Changes**
> >
> > Now that you have an app up and running, the best way to learn about Git is to use it. Before continuing, make certain that you do have an app created, as in the Try It Yourself activity, “Create a New Xcode Project.” Then, follow these steps: