and saved, a signature is computed from a digest of the notebook’s contents along with a secret key. This is stored in a database, writable only by the cur‑ rent user. By default, here’s where this database is located:

+   - %APPDATA%/jupyter/nbsignatures.db in Windows
+   - ~/Library/Jupyter/nbsignatures.db in macOS
+   - ~/.local/share/jupyter/nbsignatures.db in Linux

Each signature represents a series of outputs, which were produced by code that the user executes. As stated previously, any output generated and saved during an interactive session is considered trustworthy.

When a user opens a notebook, the server computes its signature. If it finds it in the user’s database, any HTML and JavaScript output will be trusted. Otherwise, it’s untrusted.

When collaborating on a notebook, other users will have different keys, so the notebook will be in an untrusted state when shared to them. There are three recommended methods for managing this situation:

+   - Rerun the notebook after opening (not always viable and you should trust the sender).
+   - Explicitly trust notebooks via File ▸ Trusted notebook (see Figure 5-26) or, at the CLI, run jupyter trust /path/to/notebook.ipynb. These methods load the notebook, compute a new signature, and add that signature to the user’s database
+   - Share a “notebook signatures database” and use a configuration dedi‑ cated to the project.

For detailed instructions on the last approach, along with more informa‑ tion on notebook and server security, see the documentation at https:// jupyter-notebook.readthedocs.io/en/stable/security.html.

# Turning Notebooks into Slideshows

When you complete your project, you can present the results directly from your notebook by turning it into a slideshow. This works much like Microsoft PowerPoint, with the notable difference being that you can run code live for a dynamic and immersive experience. Let’s work through an example using the modular approach, whereby you run Jupyter Notebook from the base environment.

# Installing the RISE Extension

To enable interactive coding in the slideshow, you’ll need to install the Reveal.js – Jupyter/IPython Slideshow Extension (RISE). First, shut down any currently running Jupyter notebooks. Next, open Anaconda Prompt (on Windows) or a terminal (on macOS or Linux) and run the following in the base environment:

```
conda install -c conda-forge rise
```