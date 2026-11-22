my_lab_proj/new-workspace.jupyterlab-workspace Change the new-workspace text to globular and then click Save: my_lab_proj/globular/jupyterlab-workspace To restore to a saved workspace, just open the jupyterlab-workspace file.

# Clearing the Workspace

To clear the contents of a workspace, use the reset URL parameter. The example here shows the general format:

```
http(s)://<server:port>/<lab-location>/lab/workspaces/<workspace-name>?reset
```

For example, to reset our globular workspace, in your browser's address bar, use reset, as shown here:

```
http://localhost:8888/lab/workspaces/globular?reset
```

This will configure your workspace similar to that shown in Figure 6-3. You can still restore the previous layout if you saved it in a jupyterlab-workspace file, as described in the previous section.

For more on managing workspaces, visit https://jupyterlab.readthedocs.io/en/stable/user/urls.html.

# Closing the Workspace

As with Jupyter Notebook, simply closing the browser tab does not stop JupyterLab. To completely shut it down, on the menu bar, use File > Shut Down. If you are logged in to another server rather than working locally, you can log out using File > Log Out.

> NOTE Be aware that some service providers, such as universities, might have specific logout procedures for their servers. Not following these protocols can waste allocated time resources and can result in unexpected usage fees.

# Taking Advantage of the JupyterLab Interface

Hopefully, the previous example gave you an appreciation for the JupyterLab interface. In the sections that follow, we'll take a closer look at some of its myriad components and controls. Many of these are self-explanatory, so we'll focus on the most useful and less intuitive ones.

As you saw in the globular cluster exercise, the work area lets you tie tools together in a customized layout. It also brings some nice features to Jupyter notebooks, including the ability to rearrange a notebook by dragging and dropping cells, dragging cells between notebooks to copy content, and creating multiple synchronized views of the same notebook.